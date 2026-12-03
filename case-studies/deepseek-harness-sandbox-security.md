# 在 Electron + Sandboxed Iframe 中安全处理外链跳转：沙箱预览缺陷的根因与纵深防御设计

> **来源**：[deepseek-ai/deepseek-harness Discussion #14304](https://github.com/deepseek-ai/deepseek-harness/discussions/14304) 的根因分析与架构设计，在本仓库中以最小独立 Demo 复现。
> **关键词**：Electron 安全架构、Sandboxed Iframe、最小权限原则、Threat Modeling、TDD

---

## 一、背景与问题现象

在桌面端侧边栏开启 **Interactive HTML Preview** 预览本地 `.html` 文件时，外链跳转存在两类严重体验与安全缺陷：

| 场景 | 复现代码 | 修复前行为 | 期望安全行为 |
| :--- | :--- | :--- | :--- |
| 1. 新窗口外链 | `<a href="https://..." target="_blank">` | **静默失效**，点击无任何响应 | 由系统默认浏览器安全打开 |
| 2. 同 Frame 外链 | `<a href="https://...">` | **劫持预览面板**（或在 `X-Frame-Options` 下白屏） | 由系统默认浏览器安全打开，不破坏预览面板 |
| 3. 页内锚点 | `<a href="#bottom">` | 正常滚动 | 保持页内平滑滚动，不误判为外链 |
| 4. 脚本强制跳转 | `onclick="location.href='https://...'"` | 劫持预览面板或白屏 | **静默拦截（Deny-Only）**，禁止非链接导航劫持面板或拉起外部浏览器 |

*(注：Static Preview 模式按产品安全不变量会通过 DOMPurify 移除 `href`，本方案严格保持该不变量不变。)*

---

## 二、根因分析与安全权衡（为什么不能直接加 `allow-popups`？）

### 1. 源码级根因
1. **Renderer 侧**：交互式预览使用 `blob:` / `srcdoc` 挂载 iframe，并施加了严格沙箱属性 `sandbox="allow-scripts"`（无 `allow-popups`、无 `allow-same-origin`）。Chromium 会在内核层直接丢弃来自无 `allow-popups` 沙箱的辅助浏览上下文请求，导致 `target="_blank"` 根本无法触达 Electron 主进程。
2. **主进程侧**：
   - `setWindowOpenHandler` 收不到被 Chromium 提前丢弃的弹窗请求；
   - 主窗口仅监听了主框架的 `will-navigate`，未注册 `will-frame-navigate` 保护预览子框架；
   - `setWindowOpenHandler` 与 `will-navigate` 缺少凭据/应用宿主域名校验，且 `new URL(url)` 缺少畸形 URL 保护。

### 2. 为什么拒绝"一步到位放宽沙箱"？
最偷懒的"创可贴方案"是把 iframe 改成 `sandbox="allow-scripts allow-popups"`，但这会破坏最小权限边界：
* 恶意 HTML 页面可以通过 `window.open()` 绕过父页面审计，甚至在用户任意点击时触发弹窗轰炸（Popup Spam）；
* 无法区分"用户显式点击 `<a>` 标签"与"脚本主动触发跳转"；
* 依然无法阻止同 frame 的 `location.href` 劫持预览面板。

---

## 三、三层纵深防御架构设计

在不增加 `allow-popups`、不增加 `allow-same-origin`、且不破坏 Static Preview `href`-stripping 不变量的前提下，设计 **Iframe → Parent Gate → Electron Main Process** 三层纵深防御（本仓库的实现见 `src/renderer/iframe-bridge.ts`、`src/renderer/parent-gate.ts`、`src/main/navigation-guard.ts`、`src/shared/external-url.ts`）：

```mermaid
flowchart TD
    A["用户点击预览页内元素 (Sandboxed Iframe: allow-scripts)"] --> B{"Layer 1: In-Frame Click Bridge\n(iframe-bridge.ts)"}
    B -->|"非 isTrusted / 无 userActivation / #anchor / 非 http(s)"| C["放行默认行为或忽略"]
    B -->|"合法 http(s) <a> 真实点击"| D["parent.postMessage(payload)"]
    D --> E{"Layer 2: Parent Gate\n(parent-gate.ts)"}
    E -->|"event.source !== frame.contentWindow\n或含凭据 / 非法 URL / 超过限流(5次/5s) / 1s去重"| F["静默丢弃"]
    E -->|"校验通过"| G["openExternalLink -> window.open(noopener, noreferrer)"]
    G --> H{"Layer 3a: Electron setWindowOpenHandler\n(统一 openableExternalUrl 校验)"}
    H -->|"校验通过"| I["shell.openExternal (系统默认浏览器)"]
    H -->|"畸形 URL / 含凭据 / 应用宿主域名"| J["action: deny"]

    K["脚本触发 location.href 导航"] --> L{"Layer 3b: Electron will-frame-navigate\n(!isMainFrame && name startsWith 'preview-sandbox-')"}
    L -->|"匹配 http(s) 子框架导航"| M["event.preventDefault() (严格 Deny-Only，绝不拉起外部浏览器)"]
    L -->|"嵌套远端 iframe"| N["不受影响，正常放行"]
```

### 各层核心设计要点
1. **Layer 1 — In-Frame Click Bridge（`iframe-bridge.ts`）**
   * 在预览 HTML 头部注入引导脚本，挂载捕获阶段（capture-phase）点击监听器，纯闭包实现、**不向 `window` 暴露任何全局对象**；
   * 强校验 `event.isTrusted && navigator.userActivation.isActive`，拦截脚本合成事件（`dispatchEvent(new MouseEvent(...))`）；
   * 仅拦截有效 `http:` / `https:` 链接，保留 `#fragment` 锚点及非 HTTP 协议原语义，通过 `parent.postMessage` 上报。
2. **Layer 2 — Parent Gate（`parent-gate.ts`）**
   * 严格核验 `event.source === frame.contentWindow`，防止其他窗口/子框架伪造消息；
   * 对消息结构、URL 长度与协议白名单、凭据段（`user:pass@host`）进行二次校验；
   * 引入 **限流（5 次 / 5 秒）+ 去重（1 秒窗口）** 机制，防止高频点击或异常脚本造成外部浏览器弹窗轰炸；
   * 通过注入的 `openExternalLink` 回调（`window.open(url, '_blank', 'noopener,noreferrer')`）兼容 Desktop（路由至 `shell.openExternal`）与 Web（新标签页打开）。
3. **Layer 3 — Electron 主进程纵深加固（`navigation-guard.ts` + `external-url.ts`）**
   * 注册 `will-frame-navigate`，并将作用域严格限定在 `!isMainFrame && frame.name.startsWith('preview-sandbox-')` 的 `http:`/`https:` 导航；
   * **严格 Deny-Only**：只执行 `preventDefault()`，**绝不在拦截回调里调用 `shell.openExternal`**，彻底杜绝恶意脚本通过 `location.href` 强行拉起外部浏览器，同时避免误伤嵌套的远端 iframe；
   * 抽离统一的 `openableExternalUrl` 校验器，统一收口 `setWindowOpenHandler`、`will-navigate` 的安全策略（拒绝畸形 URL、带凭据 URL 以及应用自身宿主域名）。

---

## 四、本仓库验证数据

* `pnpm run typecheck` / `pnpm run build` / `pnpm test` 全部通过；
* Vitest 单测覆盖四层模块的全部边界：URL 协议白名单与凭据拒绝、限流/去重的滑窗边界、`isTrusted`/`userActivation` 门控、引导脚本闭包隔离（含端到端脚本模拟）、`will-frame-navigate` 作用域隔离与嵌套 iframe 放行；
* `pnpm start` 可对 4 类复现用例进行端到端人工实测，右侧事件面板实时展示每一层的放行/拦截决策。

## 相关链接

* 官方社区讨论：[deepseek-ai/deepseek-harness Discussion #14304](https://github.com/deepseek-ai/deepseek-harness/discussions/14304)
