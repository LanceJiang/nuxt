1. 同构机制
同构指的是 组件代码在 客户端/服务端 两个环境运行，实现服务端生成HTML 并在客户端进行水合 生成SPA应用
 同构需要处理的问题：
    a) 环境差异
    b) 生命周期差异 服务端只进行 setup / asyncData ， 不执行 onMounted...
    c) 数据获取时序 服务器获取数据，渲染HTML 客户端复用数据，避免重复请求
    d) 路由同步  服务器根据URL匹配组件，渲染页面   客户端接管history 实现SPA
    e) 构建产物 服务端/客户端bundle 代码共享
  Nuxt 同构实现的核心机制
    a) 双入口构建
        服务端： 生成HTML，注入数据
        客户端： 挂载,水合，处理路由
    b) 数据预取/状态注入
        服务端： 执行asyncData、useFetch 等数据 存入 payload => 序列化 注入到HTML
        客户端： 读取脚本 payload 转换为payload, 数据复用
    c) 环境区分
    d) 水合
    e) 路由同构
        服务端： 根据URL创建 Vue Router梳理，通过 router.push、router.resolve匹配
        客户端： 复用服务端初始信息，监听浏览器地址变动，使用 vue router 进行管理

2. useAsyncData 的流程链路

阶段 1：服务端渲染（SSR）
```javascript
// 服务端 SSR
// 1. 用户请求页面
GET /users

// 2. Nuxt 创建 SSR Context
const ssrContext = createSSRContext(event)
const nuxtApp = createNuxtApp({ ssrContext })

// 3. 组件执行 useAsyncData
// pages/users.vue
const { data } = await useAsyncData('users', () => $fetch('/api/users'))

// 4. useAsyncData 内部流程（服务端）
export function useAsyncData(key, handler, options) {
  const nuxtApp = useNuxtApp()
  
  // 服务端：nuxtApp.isHydrating = false
  // getDefaultCachedData 返回 undefined（没有缓存）
  
  // 创建 asyncData 实例
  nuxtApp._asyncData[key] = createAsyncData(nuxtApp, key, handler, options, undefined)
  
  // 服务端立即执行
  if (import.meta.server && options.server !== false) {
    const promise = initialFetch()
    // 执行 handler 获取数据
    // await handler(nuxtApp, { signal })
  }
}

// 5. 执行 handler，获取数据
const result = await $fetch('/api/users')
// result: [{id: 1, name: 'Alice'}, {id: 2, name: 'Bob'}]

// 6. 存储到 payload
nuxtApp.payload.data['users'] = result

// 7. 渲染 HTML
const html = await renderer.renderToString(ssrContext)

// 8. 序列化 payload 到 HTML
<script>
window.__NUXT__={
  "data": {
    "users": [
      {"id": 1, "name": "Alice"},
      {"id": 2, "name": "Bob"}
    ]
  },
  "serverRendered": true
}
</script>

// 9. 返回 HTML 给浏览器
return {
  body: html,
  statusCode: 200
}
```

2：客户端水合
```javascript
// 1. 浏览器接收 HTML
<html>
<body>
  <div id="__nuxt">
    <ul>
      <li>Alice</li>
      <li>Bob</li>
    </ul>
  </div>
  
  <script>
    window.__NUXT__ = {
      "data": {
        "users": [{"id": 1, "name": "Alice"}, {"id": 2, "name": "Bob"}]
      },
      "serverRendered": true
    }
  </script>
  
  <script type="module" src="/entry.js"></script>
</body>
</html>

// 2. 浏览器执行脚本，设置全局变量
window.__NUXT__ = { data: { users: [...] }, serverRendered: true }

// 3. 加载 entry.js，初始化 Vue 应用
const vueApp = createSSRApp(RootComponent)
const nuxtApp = createNuxtApp({ vueApp })

// 4. 恢复 payload 数据
// plugins/revive-payload.client.ts
export default defineNuxtPlugin({
  async setup(nuxtApp) {
    const payload = await getNuxtClientPayload()
    // payload = window.__NUXT__
    // payload.data.users = [{id: 1, name: 'Alice'}, {id: 2, name: 'Bob'}]
    
    Object.assign(nuxtApp.payload, payload)
    // nuxtApp.payload.data['users'] = [{id: 1, name: 'Alice'}, {id: 2, name: 'Bob'}]
    
    // 标记为水合阶段
    nuxtApp.isHydrating = true
  }
})

// 5. 组件再次执行 useAsyncData
// pages/users.vue
const { data } = await useAsyncData('users', () => $fetch('/api/users'))

// 6. useAsyncData 内部流程（客户端）
export function useAsyncData(key, handler, options) {
  const nuxtApp = useNuxtApp()
  
  // 客户端：nuxtApp.isHydrating = true
  
  // 调用 getDefaultCachedData
  const cachedData = options.getCachedData(key, nuxtApp, { cause: 'initial' })
  
  // getDefaultCachedData 实现
  const getDefaultCachedData = (key, nuxtApp, ctx) => {
    if (nuxtApp.isHydrating) {
      // 关键！返回服务端传来的数据
      return nuxtApp.payload.data[key]  
      // 返回: [{id: 1, name: 'Alice'}, {id: 2, name: 'Bob'}]
    }
  }
  
  // cachedData = [{id: 1, name: 'Alice'}, {id: 2, name: 'Bob'}]
  
  // 创建 asyncData 实例，传入缓存数据
  nuxtApp._asyncData[key] = createAsyncData(
    nuxtApp, 
    key, 
    handler, 
    options, 
    cachedData  // 传入缓存数据！
  )
}

// 7. createAsyncData 使用缓存数据
function createAsyncData(nuxtApp, key, handler, options, initialCachedData) {
  const hasCachedData = initialCachedData !== undefined  // true
  
  const asyncData = {
    // 直接使用缓存数据，不执行 handler
    data: ref(initialCachedData),  // ref([{id: 1, name: 'Alice'}, ...])
    pending: shallowRef(!hasCachedData),  // false
    status: shallowRef('idle'),
    
    execute: (...args) => {
      // 检查缓存
      const cachedData = options.getCachedData(key, nuxtApp, { cause: 'initial' })
      
      if (cachedData !== undefined) {
        // 找到缓存！直接返回，不发起请求
        asyncData.data.value = cachedData
        asyncData.status.value = 'success'
        return Promise.resolve(cachedData)  // 不执行 handler！
      }
      
      // 没有缓存才会执行 handler
      return handler(nuxtApp, { signal })
    }
  }
  
  return asyncData
}

// 8. 组件获得数据
// data.value = [{id: 1, name: 'Alice'}, {id: 2, name: 'Bob'}]
// 没有发起额外的 HTTP 请求！
```

数据流转图：
服务端
    │
    ├─ useAsyncData('users', handler)
    │   └─ getDefaultCachedData() → undefined (无缓存)
    │
    ├─ execute()
    │   └─ handler() → fetch('/api/users')
    │       └─ result: [{id:1, name:'Alice'}]
    │
    ├─ nuxtApp.payload.data['users'] = result
    │
    └─ 序列化到 HTML
        └─ window.__NUXT__={data:{users:[...]}}
            │
            ▼
浏览器
    │
    ├─ 执行 <script>
    │   └─ window.__NUXT__ = {data:{users:[...]}}
    │
    ├─ 初始化 nuxtApp
    │   └─ nuxtApp.payload.data['users'] = window.__NUXT__.data.users
    │
    ├─ useAsyncData('users', handler)
    │   │
    │   ├─ getDefaultCachedData()
    │   │   └─ nuxtApp.isHydrating = true
    │   │   └─ return nuxtApp.payload.data['users'] ✓
    │   │
    │   └─ createAsyncData(cachedData)
    │       └─ data.value = cachedData
    │       └─ pending.value = false
    │       └─ 不执行 handler！
    │
    └─ 组件获得数据，无额外请求


2. useState 的作用 使用场景 以及实现方式  todo....

3. 什么情况下会导致水合失败
服务端渲染HTML 和 客户端vue生成的虚拟DOM不匹配
 场景：
     1. 使用浏览器专属API (localStorage、window、document)   Mounted/ClientOnly
     2. Math.random           改用 useState 来替换 random = useState('random', () => Math.random()) 就能保证服务端/客户端一致
     3. new Date              使用 NuxtTime 组件 / ClientOnly
     4. 第三方库相关  可以使用 import.meta.client 或者 onMounted
     5. 直接使用$fetch (前后两次 数据返回可能不一致) 改用 useFetch / useAsyncData
     6. a标签嵌套  NuxtLink嵌套   使用 自定义属性

水合问题解决方式总结：
  1 预防：使用 SSR 友好的 API
    useFetch / useAsyncData
    useState
    useCookie
  2 隔离：使用 ClientOnly 组件 、Mounted 、 import.meta.client
    浏览器专属内容
    第三方库
  3 延迟：延迟水合策略 todo...
    可见时水合
    交互时水合
    空闲时水合
  4 调试：使用开发工具
    Vue DevTools
    控制台警告
    Payload 检查


