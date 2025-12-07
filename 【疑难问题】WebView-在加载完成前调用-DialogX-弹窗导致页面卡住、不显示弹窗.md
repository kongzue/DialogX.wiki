# 疑难问题：WebView 在加载完成前调用 DialogX 弹窗导致页面卡住、不显示弹窗

## 项目使用 Cordova 

Cordova 的 splashScreen 插件会在 **WebView 的 `onPageFinished()` 回调之后**才关闭遮罩。
 但如果在加载过程中调用了 JS alert：

1. WebView 的加载线程被同步阻塞；
2. `onPageFinished()` 没有被触发；
3. splashScreen 不会关闭；
4. WebView 和 DialogX 弹窗被遮罩挡住 → 看起来像 DialogX 弹窗显示失败。

**问题排查：如何判断问题是否来自 splashScreen 未关闭（Cordova 环境）**

1. 打开调试日志，检查是否触发 `onPageFinished()`
2. 检查 splashScreen 插件是否调用了关闭方法
3. 观察遮罩界面是否挡住内容（DialogX 弹窗同样被遮罩遮住）

若发现 JS alert 触发后页面永远不关闭 splashScreen，则问题即可确认。

**如何解决：如何在使用 Cordova 的情况下解决 WebView 未加载完成导致 DialogX 无法弹出的问题？**

**方案一（不建议但最简单）：禁用 Cordova 的 splashScreen**

修改 `CordovaActivity.init()`，注释掉：

```java
cordovaInterface.pluginManager.postMessage("setupSplashScreen", splashScreen);
```

  **⚠ 风险**

- 可能破坏 Cordova 的启动流程
- 后续升级 Cordova 依赖时易冲突

**方案二（推荐）：自定义 WebViewEngine + 自定义插件监控 PageFinished 状态**

让 WebChromeClient 的 onJsAlert ， onJsConfirm ， onJsPrompt 能判断 WebView 是否加载完成：

```java
if (!CustomPlugin.pageFinished) {
    result.confirm();  // 直接放行，不显示弹窗
    return true;
}
```

复制 CordovaLib 的 SystemWebViewEngine 到自定义模块

1. 将 `org.apache.cordova.engine` 拷贝到自己的 module 修改包名以及修改为合适的类名，比如 CustomWebViewEngine ， CustomWebChromeClient 等。

2. 在 `config.xml` 设置使用自定义 webview engine:

    ```xml
    <preference name="webview" value="com.xxx.xxx.engine.CustomWebViewEngine"/>
    ```

3. 创建自定义 Cordova 插件捕获 onPageFinished

    ```java
    public class CustomPlugin extends CordovaPlugin {
        public static boolean pageFinished = false;
    
        @Override
        public Object onMessage(String id, Object data) {
            if ("onPageFinished".equals(id)) {
                pageFinished = true;
            }
            return null;
        }
    }
    ```

    并在 `res/xml/config.xml` 中注册：

    ```xml
    <feature name="CustomPlugin">
        <param name="android-package" value="xx.xx.xx.CustomPlugin" />
        <param name="onload" value="true" />
    </feature>
    ```

4. WebChromeClient 中判断页面是否加载完成

    ```java
    @Override
    public boolean onJsAlert(...) {
    
        if (!CustomPlugin.pageFinished) {
            result.confirm();    // 页面未完成时直接快速 confirm
            return true;
        }
    
        dialogsHelper.showAlert(...);
        return true;
    }
    ```

**方案三（简单可行，但较 Hack）——限制 JS 在页面加载之前调用 alert**

在 HTML 中：

```js
// 在window.pageReady为true之前禁止JS调用alert
window.pageReady = false
document.addEventListener("DOMContentLoaded", () => {
    setTimeout(() => { window.pageReady = true }, 2000)
})
```

## 项目未使用 Cordova 

虽然没有使用 Cordova，但任何 **遮罩 / loading view / 启动屏动画**也可能在 WebView 加载前阻塞弹窗。可通过以下方式解决：

**方案 A：加载未完成时统一拦截 JS 弹窗**

在SplashScreen API或其他启动动画结束时设置变量储存以及 WebChromeClient 的 onJsAlert ， onJsConfirm ， onJsPrompt 读取变量，并拦截 JS 弹窗：

```java
if (!pageFinished) {
    result.confirm();
    return true;
}
```

**方案 B：不要允许页面过早执行 alert**

使用 JS 控制变量同样有效：

```js
// 在 window.pageReady 为 true 之前禁止JS调用alert
window.pageReady = false
document.addEventListener("DOMContentLoaded", () => {
    setTimeout(() => { window.pageReady = true }, 2000)
})
```

# 备注

就算当前Activity不是 Main Activity 而是跳转过来的，但如果使用了 SplashScreen API 以及修改 WebView 使 JS 用 DialogX 做弹窗，也可能会出现这个情况

# 建议

**1. 不推荐在 WebView 加载前使用 JS 同步 alert**

同步 alert 会阻塞主线程，影响框架生命周期。

**2. 建议在加载前的提示改为 Toast / Tip，而不是 alert**

例如：

```java
DialogX.toast("Loading...");
```

**3. WebChromeClient 必须有使用“加载完成”变量作为条件**

无论是否使用 Cordova，都应该避免过早弹出 JS 对话框。

**4. 若使用 Cordova，建议使用“自定义插件 + 自定义 WebViewEngine”方案**

这是最稳定、可控、可扩展的方式。

```js
if(!window.pageReady) {
    console.warn("Alert ignored before page loaded");
    return;
}
alert("xxxx");
```