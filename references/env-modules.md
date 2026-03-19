# 环境模块属性映射表

根据 undefined 属性路径前缀匹配对应的 env 模块。

## 查找规则

1. 取 undefinedPath 的**前缀**（如 `navigator.userAgent` → 前缀 `navigator`）
2. 在下表中匹配前缀 → 找到对应模块
3. 如果模块有依赖，先加载依赖
4. 如果没有匹配，需要写 ai-generated 补丁

## 模块映射

### core/ — 核心基础（必须最先加载）

#### `core/ProxyMonitor.js`
- **提供**: `watch()`, `safefunction()`, `makeFunction()`, `__ProxyMonitor__`
- **依赖**: 无
- **说明**: 所有其他模块依赖此模块。diagnose.js 自动加载，无需手动指定。

#### `core/ProxyEnv.js`
- **提供**: 基础的 `document`, `navigator`, `location`, `history`, `screen`, `localStorage`, `sessionStorage` 代理对象
- **依赖**: `core/ProxyMonitor.js`
- **说明**: 提供最小的浏览器环境骨架。diagnose.js 自动加载。

### bom/ — Browser Object Model

#### `bom/navigator.js`
- **前缀匹配**: `navigator`
- **提供**:
  - `navigator.userAgent`, `navigator.appCodeName`, `navigator.appName`, `navigator.appVersion`
  - `navigator.platform`, `navigator.product`, `navigator.productSub`, `navigator.vendor`, `navigator.vendorSub`
  - `navigator.language`, `navigator.languages`, `navigator.onLine`
  - `navigator.hardwareConcurrency`, `navigator.maxTouchPoints`, `navigator.deviceMemory`
  - `navigator.cookieEnabled`, `navigator.doNotTrack`, `navigator.webdriver`
  - `navigator.plugins`, `navigator.mimeTypes`
  - `navigator.connection` (downlink, effectiveType, rtt, saveData)
  - `navigator.geolocation`, `navigator.permissions`, `navigator.mediaDevices`, `navigator.serviceWorker`
- **依赖**: 无

#### `bom/location.js`
- **前缀匹配**: `location`
- **提供**:
  - `location.href`, `location.protocol`, `location.host`, `location.hostname`, `location.port`
  - `location.pathname`, `location.search`, `location.hash`, `location.origin`
  - `location.assign()`, `location.replace()`, `location.reload()`, `location.toString()`
- **依赖**: 无

#### `bom/screen.js`
- **前缀匹配**: `screen`
- **提供**:
  - `screen.width`, `screen.height`, `screen.availWidth`, `screen.availHeight`, `screen.availLeft`, `screen.availTop`
  - `screen.colorDepth`, `screen.pixelDepth`
  - `screen.orientation` (angle, type, lock, unlock)
  - `screen.isExtended`
- **依赖**: 无

#### `bom/window.js`
- **前缀匹配**: `window.innerWidth`, `window.innerHeight`, `window.outerWidth`, `window.outerHeight`, `window.screenX`, `window.screenY`, `window.devicePixelRatio`, `window.isSecureContext`, `window.visualViewport`, `window.requestAnimationFrame`, `window.cancelAnimationFrame`
- **提供**:
  - 窗口尺寸: `innerWidth`, `innerHeight`, `outerWidth`, `outerHeight`, `screenX`, `screenY`, `pageXOffset`, `pageYOffset`
  - 视口: `devicePixelRatio`, `isSecureContext`, `origin`, `crossOriginIsolated`
  - 框架: `length`, `frames`, `parent`, `top`, `self`, `opener`
  - `visualViewport` 对象
  - 方法: `alert()`, `confirm()`, `prompt()`, `open()`, `close()`, `focus()`, `blur()`, `print()`, `scroll()`, `scrollTo()`, `scrollBy()`, `requestAnimationFrame()`, `cancelAnimationFrame()`
- **依赖**: 无
- **注意**: 此模块不提供 window 本身（sandbox 已是 window），而是补充窗口级属性

#### `bom/storage.js`
- **前缀匹配**: `localStorage`, `sessionStorage`
- **提供**:
  - `localStorage.getItem()`, `localStorage.setItem()`, `localStorage.removeItem()`, `localStorage.clear()`, `localStorage.key()`, `localStorage.length`
  - `sessionStorage`（同上接口）
  - `StorageEvent` 构造函数
- **依赖**: 无

#### `bom/crypto.js`
- **前缀匹配**: `crypto`
- **提供**:
  - `crypto.getRandomValues()`
  - `crypto.randomUUID()`
  - `crypto.subtle.digest()`, `crypto.subtle.encrypt()`, `crypto.subtle.decrypt()`
  - `crypto.subtle.sign()`, `crypto.subtle.verify()`
  - `crypto.subtle.generateKey()`, `crypto.subtle.importKey()`, `crypto.subtle.exportKey()`
  - `crypto.subtle.deriveKey()`, `crypto.subtle.deriveBits()`
- **依赖**: 无
- **⚠️ 关键**: JSVMP 类加密依赖此模块（如 a_bogus 签名计算）

#### `bom/performance.js`
- **前缀匹配**: `performance`
- **提供**:
  - `performance.now()`, `performance.timeOrigin`
  - `performance.timing`（Navigation Timing）
  - `performance.navigation`
  - `performance.memory`（Chrome 特有）
  - `performance.mark()`, `performance.clearMarks()`, `performance.measure()`, `performance.clearMeasures()`
  - `performance.getEntries()`, `performance.getEntriesByName()`, `performance.getEntriesByType()`
- **依赖**: 无
- **⚠️ 关键**: JSVMP 依赖 `performance.now()` 和 `performance.timeOrigin` 做时间戳

#### `bom/console.js`
- **前缀匹配**: `console`（仅当需要完整 console API 时）
- **提供**: 完整的 `console.*` 方法（log, info, warn, error, debug, assert, group, table, dir, trace, time, count 等）
- **依赖**: 无
- **说明**: diagnose.js 已内置基础 console，仅在需要 `console.table` 等高级方法时加载

#### `bom/observers.js`
- **前缀匹配**: `MutationObserver`, `IntersectionObserver`, `ResizeObserver`, `PerformanceObserver`
- **提供**: 上述四个 Observer 类的完整实现
- **依赖**: `core/ProxyMonitor.js`

### dom/ — Document Object Model

#### `dom/event.js`
- **前缀匹配**: `Event`, `CustomEvent`, `UIEvent`, `MouseEvent`, `KeyboardEvent`, `FocusEvent`, `InputEvent`, `WheelEvent`, `TouchEvent`, `PointerEvent`, `SubmitEvent`
- **提供**: 完整的事件类体系 + `addEventListener/removeEventListener/dispatchEvent`
- **依赖**: 无
- **加载顺序**: 应在 document.js 之前

#### `dom/document.js`
- **前缀匹配**: `document`
- **提供**:
  - 元数据: `document.URL`, `document.domain`, `document.referrer`, `document.title`, `document.cookie`, `document.readyState`, `document.contentType`
  - 节点: `document.documentElement`, `document.head`, `document.body`, `document.childNodes`, `document.children`
  - 查询: `document.getElementById()`, `document.getElementsByClassName()`, `document.getElementsByTagName()`, `document.getElementsByName()`, `document.querySelector()`, `document.querySelectorAll()`
  - 创建: `document.createElement()`, `document.createTextNode()`, `document.createDocumentFragment()`, `document.createComment()`, `document.createAttribute()`, `document.createEvent()`, `document.createRange()`
  - 内容: `document.write()`, `document.writeln()`, `document.open()`, `document.close()`
  - 事件: `document.addEventListener()`, `document.removeEventListener()`, `document.dispatchEvent()`
  - 底层类: `Node`, `Element`, `Document`, `CSSStyleDeclaration`, `DOMTokenList`, `NamedNodeMap`
- **依赖**: `core/ProxyMonitor.js`
- **体积**: 103KB — 是最大的模块

#### `dom/elements.js`
- **前缀匹配**: `HTMLElement`, `HTMLDivElement`, `HTMLCanvasElement`, `HTMLImageElement`, `HTMLVideoElement`, `HTMLAudioElement`, `HTMLInputElement`, `HTMLFormElement`, `HTMLScriptElement`, `HTMLStyleElement`, `HTMLIFrameElement` 等
- **提供**: 完整的 HTML 元素类体系（20+ 元素类型）
- **依赖**: **必须在 `dom/document.js` 之后加载**（依赖 Element 基类）

### webapi/ — Web API

#### `webapi/fetch.js`
- **前缀匹配**: `fetch`, `Headers`, `Request`, `Response`
- **提供**: `fetch()` 函数, `Headers`, `Request`, `Response` 类
- **依赖**: 无

#### `webapi/xhr.js`
- **前缀匹配**: `XMLHttpRequest`
- **提供**: 完整的 `XMLHttpRequest` 类（含 readyState, response, events 等）
- **依赖**: 无
- **说明**: diagnose.js 已有基础 XMLHttpRequest stub，加载此模块可获得完整实现

#### `webapi/blob.js`
- **前缀匹配**: `Blob`, `File`, `FileList`, `FileReader`, `FormData`
- **提供**: `Blob`, `File`, `FileList`, `FileReader`, `FormData` 类
- **依赖**: 无

#### `webapi/url.js`
- **前缀匹配**: `URL`, `URLSearchParams`
- **提供**: `URL` (含 `createObjectURL`, `revokeObjectURL`), `URLSearchParams`
- **依赖**: 无

#### `webapi/network.js`
- **前缀匹配**: `__NetworkStore__`, `__NetworkMock__`
- **提供**: 网络请求监控和 mock 系统
- **依赖**: `webapi/xhr.js`, `webapi/fetch.js`（需要先有 XHR 和 fetch）
- **说明**: 通常仅在需要网络 mock 时加载

### timer/ — 定时器

#### `timer/timeout.js`
- **前缀匹配**: `setTimeout`, `setInterval`, `clearTimeout`, `clearInterval`
- **提供**: 完整的定时器实现（含 ID 跟踪）
- **依赖**: 无
- **说明**: diagnose.js 已有基础 stub（返回 0），加载此模块可获得带 ID 管理的实现

### encoding/ — 编码

#### `encoding/atob.js`
- **前缀匹配**: `atob`, `btoa`
- **提供**: Base64 编解码
- **依赖**: 无
- **说明**: diagnose.js 已内置，通常无需额外加载

#### `encoding/textencoder.js`
- **前缀匹配**: `TextEncoder`, `TextDecoder`
- **提供**: `TextEncoder`（UTF-8）, `TextDecoder`（多编码支持：UTF-8, ASCII, ISO-8859-1, GBK, GB2312, GB18030, Windows-1252）
- **依赖**: 无

### ai-generated/ — AI 生成的补丁

#### `ai-generated/_index.js`
- **提供**: `__aiGeneratedEnv__` 管理系统
- **说明**: 管理动态生成的补丁代码。通常由 Claude 在补环境流程中自动生成新补丁文件放入此目录。
