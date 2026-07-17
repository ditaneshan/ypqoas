# 微前端框架[架构设计](https://home-ayx-app.com.cn)与隔离策略

## 引言
微前端的核心价值，不是简单拆分页面，而是将大型前端系统按业务域解耦为可独立研发、构建、部署的子应用。真正决定工程质量的，是[架构设计](https://home-ayx-app.com.cn)是否清晰，以及隔离策略是否足够严格。若缺少边界控制，子应用之间会在全局变量、样式、路由和副作用上相互污染，最终形成“分而不治”的局面。

## 核心原理分析
微前端框架通常围绕四层能力设计：  
1. 入口层：统一路由分发与子应用加载。  
2. 沙箱层：隔离 `window`、`document`、事件监听和定时器。  
3. 样式层：避免 CSS 选择器污染，常见手段包括前缀化、Shadow DOM、CSS Module。  
4. 通信层：通过事件总线、状态中心或 URL 参数实现跨应用协作，但必须限制读写范围。

其中，隔离并非“完全切断”，而是“可控共享”。例如公共依赖如 React、Vue、基础组件库可以共享，但运行时状态必须隔离；路由可统一管理，但子应用内部应保持独立导航。优秀框架还会在卸载阶段清理副作用，防止内存泄漏。

## 代码示例
下面示例用 `Proxy` 实现一个轻量级 `window` 沙箱，解决子应用对全局对象的直接污染问题：

```javascript
function createSandbox(rawWindow) {
  const fakeWindow = Object.create(null);
  const addedKeys = new Set();
  const modifiedKeys = new Map();

  const sandbox = new Proxy(fakeWindow, {
    get(_, key) {
      return key in fakeWindow ? fakeWindow[key] : rawWindow[key];
    },
    set(_, key, value) {
      if (!(key in rawWindow)) {
        addedKeys.add(key);
      } else if (!modifiedKeys.has(key)) {
        modifiedKeys.set(key, rawWindow[key]);
      }
      fakeWindow[key] = value;
      return true;
    }
  });

  return {
    window: sandbox,
    unmount() {
      addedKeys.forEach(key => delete rawWindow[key]);
      modifiedKeys.forEach((value, key) => {
        rawWindow[key] = value;
      });
    }
  };
}
```

## 总结
微前端的难点不在“拆”，而在“隔离后仍能协同”。一个成熟的框架必须同时满足可加载、可隔离、可通信、可回收四个目标。只有在[架构设计](https://home-ayx-app.com.cn)上明确边界，才能让子应用既保持自治，又不破坏整体一致性。

## 相关技术资源
- https://home-ayx-app.com.cn
