# Hi, I'm Ella (`ella-ai-labs`) 👋

AI Engineering & Open-Source Contributor — focusing on **Agent Systems, LLM Infrastructure, and Desktop/Sandbox Security**.

---

## 🌟 Featured Engineering Case Study

### [在 Electron + Sandboxed Iframe 中安全处理外链跳转：DeepSeek Harness 沙箱预览缺陷的根因与纵深防御设计](./case-studies/deepseek-harness-sandbox-security.md)

* **Origin**: Diagnosed and proposed a 3-layer defense-in-depth fix for interactive HTML preview external links in [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) (289k+ Stars, [Discussion #14304](https://github.com/deepseek-ai/deepseek-harness/discussions/14304)).
* **Standalone Verifiable Demo**: **[electron-sandboxed-preview-security-demo](https://github.com/ella-ai-labs/electron-sandboxed-preview-security-demo)** — Clean-room minimal Electron + TypeScript implementation with **75 Vitest tests (100% statements/functions/lines, 98.9% branches)** covering all 3 security layers.
* **Key Security Principles**:
  * **No Sandbox Loosening**: Keeps `sandbox="allow-scripts"` without adding `allow-popups` or `allow-same-origin`.
  * **Layer 1 (In-Frame Click Bridge)**: Closure-scoped capture-phase listener gated on `event.isTrusted && navigator.userActivation.isActive`, preserving `#anchor` scrolling.
  * **Layer 2 (Parent Gate)**: Strict `event.source === frame.contentWindow` binding, unified URL/credential/host validation, sliding-window rate limit (`5/5s`), and `1s` deduplication.
  * **Layer 3 (Electron Main Process)**: Scoped **deny-only** `will-frame-navigate` guard (`!isMainFrame && frame.name.startsWith('preview-sandbox-')`) to stop `location.href` panel hijacks without breaking nested remote iframes, plus hardened `setWindowOpenHandler`.

```mermaid
flowchart LR
    A["Sandboxed Iframe\n(allow-scripts)"] -->|"Layer 1: Click Bridge\nisTrusted + userActivation"| B["Parent Gate\n(event.source + 5/5s limit + 1s dedup)"]
    B -->|"Layer 3a: setWindowOpenHandler\nunified openableExternalUrl"| C["System Browser\n(shell.openExternal)"]
    D["Script location.href"] -->|"Layer 3b: scoped will-frame-navigate"| E["Deny-Only Block\n(preventDefault)"]
```

👉 **[Read the Full Case Study (中文完整复盘)](./case-studies/deepseek-harness-sandbox-security.md)** · **[Explore the Runnable Electron Demo Repo](https://github.com/ella-ai-labs/electron-sandboxed-preview-security-demo)** · **[View Original Discussion #14304](https://github.com/deepseek-ai/deepseek-harness/discussions/14304)**
