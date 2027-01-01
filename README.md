# 智械核芯 · 星仪引擎（omnic-core-engine）

- 当前版本：**v6.7.0（stable 正式版）** · 更新日期：2027-01-01
- 构建形式：**标准语法压缩构建版（零混淆）**（esbuild AST 级压缩，无控制流平坦化 / 无字符串加密）
- 访问说明：无口令门禁（`main` 正式分支），兼容新老版本 TauriTavern（含 v2.5.1 / Canary）与经典 SillyTavern
- 离线回退快照：`v6.5.1.min.js`、`v5.2.0.min.js`（`dist/versions/`）
- 发行包总大小：**4.27 MB**

## v6.7.0 更新要点

v6.7.0 正式版（main 分支 · 标准语法压缩构建版（零混淆） · 无口令）：①【修复】清理确认签名自相矛盾 bug——diag.min.js 的 Ot() 移除非破坏性备份选项 backupReasoning 与 exportMvuSidecar，勾选「备份思维链」后再点「直接清理（不导出）」不再误报签名失效；②【优化】重做 ANIMATED_ORB_VRAM 媒体探测（wn() 与 _scanQuickFindings() 共享 _scanMediaAudit()）——排除 1×1 透明 data:image/gif 占位图、≤2×2 小图、getClientRects() 为空或隐藏的节点及无源/隐藏视频挂件，并细分输出文案（动图悬浮球 / GIF 头像 / 视频挂件 / 页面外围 GIF）；③【合并 v6.6.10 体验与审计升级】全站按钮统一为日/夜双套高光全胶囊风格（border-radius:999px，零 backdrop-filter）并按「主操作 → 辅助/复制/导出 → 清空/危险」重排操作栏；补齐 e21（save-gzip）运行期 ckPlusFetch/rbChatGuard 旁路、diag.min.js RedBird 保护（Hs 与孤儿配置正则）、主页「最近聊天」直达 _wdInFlight 12s 超时解锁与核心基座第 18 项实时状态展示。保留 v6.5.1 + v5.2.0 正式版离线回退快照。

## 5 个懒加载模块校验哈希（SHA-256 前 8 位）

| 模块 | 文件 | 体积 | SHA-256[:8] |
|---|---|---|---|
| `diag` | `dist/engine/diag.min.js` | 281.0 KB | `f91f0c1d` |
| `uifold` | `dist/engine/ui-fold.min.js` | 132.7 KB | `8dffeac4` |
| `hazard` | `dist/engine/hazard.min.js` | 112.1 KB | `421e42a2` |
| `eg` | `dist/engine/event-gate.min.js` | 40.5 KB | `f362bcf0` |
| `panel` | `dist/engine/panel.min.js` | 319.7 KB | `4d4ee1cd` |

## 核心产物说明

| 文件 | 体积 | 说明 |
|---|---|---|
| `dist/core.min.js` | 34.7 KB | 正式版入口路由（无口令）/ 离线回退切换 |
| `dist/engine/runtime.min.js` | 337.4 KB | 运行时核心与 18 项常驻基座 |
| `dist/theme/modal-css.min.js` | 54.1 KB | 象牙/黑曜双主题全胶囊按钮样式（CSS AST 压缩，零 backdrop-filter） |
| `dist/versions/v6.5.1.min.js` | 1502.2 KB | 正式版离线回退快照 |
| `dist/versions/v5.2.0.min.js` | 1239.5 KB | 正式版离线回退快照 |
