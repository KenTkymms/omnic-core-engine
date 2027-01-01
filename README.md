# 智械核芯 · 星仪引擎（omnic-core-engine）

- 当前版本：**v6.7.4（stable 正式版）** · 更新日期：2027-01-02
- 构建形式：**标准语法 AST 压缩构建版（零混淆、零代码注释）**（esbuild AST 级压缩，无控制流平坦化 / 无字符串加密）
- 访问说明：无口令门禁（`main` 正式分支），兼容新老版本 TauriTavern（含 v2.5.1 / Canary）与经典 SillyTavern
- 离线回退快照：`v6.5.1.min.js`、`v5.2.0.min.js`（`dist/versions/`）
- 发行包总大小：**4.31 MB**

## v6.7.4 更新要点

v6.7.4 正式版（main 分支 · 标准语法 AST 压缩构建版（零混淆、零代码注释） · 无口令 · 严格 0 侵入）：①【前端卡片防横溢护盾（iframeOverflowGuard）彻底重构】移除会腰斩长卡片的 max-height:100dvh；给 .mes_block / .mes_text 补齐 min-width:0;max-width:100% 修复 flex 横溢根因；仅在 @supports (overflow-x:clip) 且 JS 实测横溢的楼层打 data-oce-clip-x="1"（不破坏 sticky、不误裁悬浮弹窗）；严格先批量读再批量写、零流式开销、零滚屏监听，跳过离屏/休眠/深卸载楼层与外部/TT 占位；超宽 div/pre 与 <table> 的父块打 data-oce-scroll-x="1"（不包裹 DOM、不改 table display、兼容 foldLongTables 与防重复滚动条，保护媒体宿主不被误加横滚）；超宽未缩放 iframe/video/canvas 打 data-oce-clamp-w="1"（仅无内联 height 的 video/canvas 附加 data-oce-clamp-h="1"，自动跳过 transform/zoom 缩放卡、作者横滚容器与 fixed/absolute 浮层）；窗口变宽无震荡自动恢复，避让超频引擎（oceActive），关闭/销毁 100% 清除 4 项标记属性；②【v6.7.3 深度审计与上线复审修复】仅开 bgWakeLock（未开音频保活）不再启动无效心跳 Worker/BroadcastChannel；保活与提醒全关时 0 看门狗开销；原生 TT 下通过 sysNotifyOn 严防导入配置误弹系统通知，ST/WebHost 独立通知与 genDoneSound 去重；_kaPreUnlock 补齐 12s 自动释放定时器；unbindAudioEv 重置 __oceKaBound 并用 selfPausing 包裹 WAV 时长切换；_srSave/_srClear 仅在 prevIdb 为真时访问 IndexedDB 删除；③【滑屏热路径专项减负（对齐并超越 v6.5.1 轻快体感）】主引擎与 iframe-budget 均恢复静态 rootMargin，彻底移除滑屏回调内 scrollTop 读取与方向反转拆建 IntersectionObserver；iframe-budget 滚屏期延后脱水/恢复，停滚后再静默结算；Ro() 编辑态扫描增加 O(1) 短路并将休眠迟滞从 2 收紧为 1（减少多养重楼层）；heightPrewarm 改为先批量读 offsetHeight 再批量写 containIntrinsicBlockSize（消除预热期强制同步重排）。完整保留 v6.7.3 全部功能及 v6.5.1 + v5.2.0 正式版离线回退快照。

## 5 个懒加载模块校验哈希（SHA-256 前 8 位）

| 模块 | 文件 | 体积 | SHA-256[:8] |
|---|---|---|---|
| `diag` | `dist/engine/diag.min.js` | 281.6 KB | `e28951e7` |
| `uifold` | `dist/engine/ui-fold.min.js` | 135.7 KB | `51e7e9de` |
| `hazard` | `dist/engine/hazard.min.js` | 132.5 KB | `c5c79e8e` |
| `eg` | `dist/engine/event-gate.min.js` | 40.5 KB | `0593f0ed` |
| `panel` | `dist/engine/panel.min.js` | 326.0 KB | `b7312412` |

## 核心产物说明

| 文件 | 体积 | 说明 |
|---|---|---|
| `dist/core.min.js` | 34.7 KB | 正式版入口路由（无口令）/ 离线回退切换 |
| `dist/engine/runtime.min.js` | 344.2 KB | 运行时核心与 18 项常驻基座 |
| `dist/theme/modal-css.min.js` | 54.5 KB | 象牙/黑曜双主题全胶囊按钮样式（CSS AST 压缩，零 backdrop-filter） |
| `dist/versions/v6.5.1.min.js` | 1502.2 KB | 正式版离线回退快照 |
| `dist/versions/v5.2.0.min.js` | 1239.5 KB | 正式版离线回退快照 |
