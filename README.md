# 智械核芯 · 星仪引擎（omnic-core-engine）

- 当前版本：**v6.7.6 LAB（experimental）** · 更新日期：2027-01-02
- 构建形式：**标准语法 AST 压缩构建版（零混淆、零代码注释）**（esbuild AST 级压缩，无控制流平坦化 / 无字符串加密）
- 访问说明：含 `lab` 分支口令门禁（`dist/core.min.js`），基于 v6.7.5 `main` 构建，兼容新老版本 TauriTavern（含 v2.5.1 / Canary）与经典 SillyTavern
- 离线回退快照：`v6.5.1.min.js`、`v5.2.0.min.js`（`dist/versions/`）
- 发行包总大小：**4.32 MB**

## v6.7.6 更新要点

v6.7.6 LAB（experimental 分支 · 基于 v6.7.5 main · 标准语法 AST 压缩构建版（零混淆、零代码注释） · 含口令门禁 · 严格 0 侵入）：①【新手 3 步速通引导（纯懒加载 · 零常驻开销）】完整实现于 dist/engine/panel.min.js，不触碰 runtime.min.js、进酒馆不弹窗挡屏；仅新用户首次打开面板时在「仪表」顶部展开轻量引导卡（已升级老用户、手动调过挡位/开关或存在历史配置键默认折叠不打扰）；顶栏主题切换左侧常驻「?」回看按钮，随时可重开；3 步覆盖「选挡位（18 项核心基座自动生效）」「3 个最实用体验开关（草稿与断流防丢 / 后台音频保活含 TT 双保险与省电无限制备注 / 防误触重生成）」「状态含义与异常自救（绿字 0 / 红字已自动让权 / 中风险 / 一键脱困与 v6.5.1、v5.2.0 离线快照）」，含放大字体提示「行墨喵喵喵不准用」，支持 1/3→2/3→3/3 翻页、不再提示/知道了（写入 omnic-core-tt:guide-seen，已自动豁免孤儿清理且 onClean 可净清）；复用 --om-* 双主题变量与 360px 窄屏适配（零 backdrop-filter）；②【LAB 口令门禁】基于 v6.7.5 main 迁入 lab 分支口令门禁（dist/core.min.js，omnic_dc_auth_ver 校验）；③【完整继承 v6.7.5 全部改进】通知避让与音频保活彻底拆分（TT Android/iOS 手动开启 bgAudioKeepAlive 可与原生后台服务双保险协同，通知继续去重）、MediaStreamDestination 静音无限流 + 16044B WAV 回退 + 3 项保活 bug 修复、pluginTurbo PiP/流媒体豁免、前端卡片防横溢护盾重构、滑屏热路径专项减负与 v6.5.1 + v5.2.0 离线回退快照。

## 5 个懒加载模块校验哈希（SHA-256 前 8 位）

| 模块 | 文件 | 体积 | SHA-256[:8] |
|---|---|---|---|
| `diag` | `dist/engine/diag.min.js` | 281.6 KB | `c508ffa8` |
| `uifold` | `dist/engine/ui-fold.min.js` | 135.7 KB | `b25b04af` |
| `hazard` | `dist/engine/hazard.min.js` | 128.1 KB | `33a15e65` |
| `eg` | `dist/engine/event-gate.min.js` | 40.5 KB | `c7f5505a` |
| `panel` | `dist/engine/panel.min.js` | 331.8 KB | `c3c7226b` |

## 核心产物说明

| 文件 | 体积 | 说明 |
|---|---|---|
| `dist/core.min.js` | 42.3 KB | 入口路由与 lab 口令门禁 / 离线回退切换 |
| `dist/engine/runtime.min.js` | 345.0 KB | 运行时核心与 18 项常驻基座（未混入引导代码） |
| `dist/theme/modal-css.min.js` | 54.5 KB | 象牙/黑曜双主题全胶囊按钮样式（CSS AST 压缩，零 backdrop-filter） |
| `dist/versions/v6.5.1.min.js` | 1502.2 KB | 正式版离线回退快照 |
| `dist/versions/v5.2.0.min.js` | 1239.5 KB | 正式版离线回退快照 |
