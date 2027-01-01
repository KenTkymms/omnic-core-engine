# 智械核芯 · 星仪引擎（omnic-core-engine）

- 当前版本：**v6.6.10 LAB（experimental）** · 更新日期：2027-01-01
- 构建形式：**标准语法压缩构建版（零混淆）**（esbuild AST 级压缩，无控制流平坦化 / 无字符串加密）
- 访问说明：保留 lab 分支口令门禁（`dist/core.min.js`），兼容新老版本 TauriTavern（含 v2.5.1 / Canary）与经典 SillyTavern
- 离线回退快照：`v6.5.1.min.js`、`v5.2.0.min.js`（`dist/versions/`）
- 发行包总大小：**4.28 MB**

## v6.6.10 更新要点

v6.6.10 实验版（lab 分支 · 全量胶囊按钮统一 + 审计修复 + 标准语法压缩构建版（零混淆））：①【按钮系统全面统一】参考象牙白高光胶囊风格，重构 modal-css.min.js 统一全胶囊按钮体系（border-radius:999px、日/夜双套渐变斜角与顶缘高光、零 backdrop-filter），新增 .is-icon / .is-full / .is-dashed / .is-card / .is-card-row / .omnic-btn-grid-diag，同步将 tabs、probe-tabs、xray-seg、entry-pill、orbit-chip、xray-pill 统一为圆润胶囊风格，移除 panel.min.js 4 处内联 <style> 冲突高度覆盖与全部 69 处按钮内联样式硬编码；②【按钮排序合理化】全站统一为「主操作 → 辅助/复制/导出 → 清空/危险操作」逻辑顺序（探测中心 DOM/切房/后台刷新、聊天体积透视头部与主操作栏、诊断日志三栏网格、孤儿扫描与安全回收站、本地存储占用独立操作行、版本切换检查更新主次）；③【核心审计修复】save-gzip.min.js（e21）补齐运行期 ckPlusFetch / rbChatGuard 双处旁路防护；diag.min.js Hs 与扩展配置保护正则补齐 RedBird（rbt/redbird）保护；runtime.min.js 主页「最近聊天」直达 _wdInFlight 增设 12s 超时解锁与 token 守卫防卡死；panel.min.js 核心基座清单补齐第 18 项「主页『最近聊天』直达」实时状态展示。保留 lab 口令门禁与 v6.5.1 + v5.2.0 正式版离线回退快照。

## 5 个懒加载模块校验哈希（SHA-256 前 8 位）

| 模块 | 文件 | 体积 | SHA-256[:8] |
|---|---|---|---|
| `diag` | `dist/engine/diag.min.js` | 280.4 KB | `b6f2ee22` |
| `uifold` | `dist/engine/ui-fold.min.js` | 132.7 KB | `0151e67c` |
| `hazard` | `dist/engine/hazard.min.js` | 112.1 KB | `e82a1fec` |
| `eg` | `dist/engine/event-gate.min.js` | 40.5 KB | `0467e83c` |
| `panel` | `dist/engine/panel.min.js` | 319.7 KB | `1459c522` |

## 核心产物说明

| 文件 | 体积 | 说明 |
|---|---|---|
| `dist/core.min.js` | 42.2 KB | 入口路由与 lab 口令门禁 / 离线回退切换 |
| `dist/engine/runtime.min.js` | 337.4 KB | 运行时核心与 18 项常驻基座 |
| `dist/theme/modal-css.min.js` | 54.1 KB | 象牙/黑曜双主题全胶囊按钮样式（CSS AST 压缩，零 backdrop-filter） |
| `dist/versions/v6.5.1.min.js` | 1502.2 KB | 正式版离线回退快照 |
| `dist/versions/v5.2.0.min.js` | 1239.5 KB | 正式版离线回退快照 |
