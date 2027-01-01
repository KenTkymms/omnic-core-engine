# 智械核芯 · 星仪引擎（omnic-core-engine）

- 当前版本：**v6.7.5（stable 正式版）** · 更新日期：2027-01-02
- 构建形式：**标准语法 AST 压缩构建版（零混淆、零代码注释）**（esbuild AST 级压缩，无控制流平坦化 / 无字符串加密）
- 访问说明：无口令门禁（`main` 正式分支），兼容新老版本 TauriTavern（含 v2.5.1 / Canary）与经典 SillyTavern
- 离线回退快照：`v6.5.1.min.js`、`v5.2.0.min.js`（`dist/versions/`）
- 发行包总大小：**4.30 MB**

## v6.7.5 更新要点

v6.7.5 正式版（main 分支 · 标准语法 AST 压缩构建版（零混淆、零代码注释） · 无口令 · 严格 0 侵入）：①【保活极简重构：修复 3 个自有 bug + MediaStreamDestination 静音无限流】移除三模式（keepAliveMode）、PiP 画中画、多平台 WAV 分档、Web Worker/BroadcastChannel 心跳诊断与 mediaSession 接管，改为单一干净路线——主通道使用 AudioContext(1Hz) → Gain(1e-4) → createMediaStreamDestination() → <audio>.srcObject 静音无限流（零 Blob URL、零循环接缝、仅 ambient 不抢音乐）；不支持或运行出错时自动无感回退固定 16044 字节静音 WAV Blob；同步修复星仪自身 3 个 bug（du() 预加载补齐 bgAudioKeepAlive/bgWakeLock + 发送手势同步预解锁 + 12s 空点自动释放、慢首包/非流式看门狗不误杀、pause/ended/stalled/error 与 AudioContext statechange 退避自恢复及 NotAllowedError 立刻止血）；②【补漏：pluginTurbo 视频暂停豁免外部 PiP / 流媒体】pd() 与 Ze() 跳过 document.pictureInPictureElement、webkitPresentationMode==='picture-in-picture'、带 srcObject 的流媒体视频及 #keepalive-pip-dialog / .ka-hero 等保活容器，避免误杀阿瓜雲等外挂 PiP 保活；③【通知避让与音频保活彻底拆分（TT 双保险协同）】通知/提示音（bgDoneAlert / bgSystemNotify / genDoneSound）继续避让 TT 原生后台通知（hasTtAndroidFgService / hasTtIosBgService / generation_notifications_enabled）、Di-SillyTavern-BackgroundMessageLive 与阿瓜雲通知，原生 TT 隐藏并严禁误弹 bgSystemNotify；音频保活（bgAudioKeepAlive，默认关）不再被 hasTtNativeBg 拦截或隐藏，仅避让外部前端音频保活（砚台 st-mate、阿瓜雲 DOM + 只读 Web Lock），在 Android / iOS TT 上手动开启时可与 TT 原生后台服务双保险协同保住 WebView；旧配置导入自动忽略 keepAliveMode 无警告；④【完整继承 v6.7.4 全部优化】前端卡片防横溢护盾重构、滑屏热路径专项减负（静态 rootMargin、iframe-budget 滚屏期延后整理、Ro() O(1) 短路与 _hy=1、heightPrewarm 批量读写）、inputDraftGuard IDB 扩容及 v6.5.1 + v5.2.0 正式版离线回退快照。

## 5 个懒加载模块校验哈希（SHA-256 前 8 位）

| 模块 | 文件 | 体积 | SHA-256[:8] |
|---|---|---|---|
| `diag` | `dist/engine/diag.min.js` | 281.6 KB | `9ea9f68c` |
| `uifold` | `dist/engine/ui-fold.min.js` | 135.7 KB | `82e1162d` |
| `hazard` | `dist/engine/hazard.min.js` | 128.1 KB | `d191a201` |
| `eg` | `dist/engine/event-gate.min.js` | 40.5 KB | `8199f9a7` |
| `panel` | `dist/engine/panel.min.js` | 323.9 KB | `ae1f99cb` |

## 核心产物说明

| 文件 | 体积 | 说明 |
|---|---|---|
| `dist/core.min.js` | 34.7 KB | 正式版入口路由（无口令）/ 离线回退切换 |
| `dist/engine/runtime.min.js` | 345.0 KB | 运行时核心与 18 项常驻基座 |
| `dist/theme/modal-css.min.js` | 54.5 KB | 象牙/黑曜双主题全胶囊按钮样式（CSS AST 压缩，零 backdrop-filter） |
| `dist/versions/v6.5.1.min.js` | 1502.2 KB | 正式版离线回退快照 |
| `dist/versions/v5.2.0.min.js` | 1239.5 KB | 正式版离线回退快照 |
