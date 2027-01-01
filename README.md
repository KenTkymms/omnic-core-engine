# 智械核芯 · 星仪引擎（omnic-core-engine）

- 当前版本：**v6.7.2（stable 正式版）** · 更新日期：2027-01-01
- 构建形式：**标准语法 AST 压缩构建版（零混淆、零代码注释）**（esbuild AST 级压缩，无控制流平坦化 / 无字符串加密）
- 访问说明：无口令门禁（`main` 正式分支），兼容新老版本 TauriTavern（含 v2.5.1 / Canary）与经典 SillyTavern
- 离线回退快照：`v6.5.1.min.js`、`v5.2.0.min.js`（`dist/versions/`）
- 发行包总大小：**4.27 MB**

## v6.7.2 更新要点

v6.7.2 正式版（main 分支 · 标准语法 AST 压缩构建版（零混淆、零代码注释） · 无口令）：①【美化与溢出彻底修复】modal-css.min.js 为 .omnic-btn 与 .omnic-xray-pill 补齐 max-width/overflow/text-overflow 胶囊防穿框保护，.omnic-btn.is-full 支持多行自适应换行，收紧 2/3 栏网格左右内边距；②【确认框排版重构】聊天瘦身 #omnic-xray-confirm 与 #omnic-xray-mvu-confirm 告别 3 按钮硬挤单行（移除 flex:1.25/1 内联权重），改为清晰的「2 列等宽主操作（备份后清理 / 直接清理）+ 全宽取消」两行布局，并精简窄屏按钮文案（直接清理 / 导出备份 / 导入恢复 / 清空 / 强制关闭基座文案）；③【折叠栏右上角角标统一】去掉冗余的「已开」「开关」「· N项不用开」「·含2按钮」「·含1按钮」文案，统一为简洁 K/T 与「常驻 6/6 · K/T」格式；④【小 Bug 修复】极限减压（risk）总开关关闭时补齐「已暂停」态并在单开关切换时实时刷新角标；macroAndSaveFastPath 补齐 hasNativeMacroFast 判定，与老版 TT 实际让权逻辑保持一致。完整保留 v6.7.1 全部修复（防回涨不重载、确认签名、精准动图探测、RedBird 保护、e21 旁路、18 项基座）及 v6.5.1 + v5.2.0 正式版离线回退快照。

## 5 个懒加载模块校验哈希（SHA-256 前 8 位）

| 模块 | 文件 | 体积 | SHA-256[:8] |
|---|---|---|---|
| `diag` | `dist/engine/diag.min.js` | 281.0 KB | `e9572198` |
| `uifold` | `dist/engine/ui-fold.min.js` | 132.7 KB | `288c475e` |
| `hazard` | `dist/engine/hazard.min.js` | 112.1 KB | `4d98bc99` |
| `eg` | `dist/engine/event-gate.min.js` | 40.5 KB | `0d043dd3` |
| `panel` | `dist/engine/panel.min.js` | 320.0 KB | `434c4e27` |

## 核心产物说明

| 文件 | 体积 | 说明 |
|---|---|---|
| `dist/core.min.js` | 34.7 KB | 正式版入口路由（无口令）/ 离线回退切换 |
| `dist/engine/runtime.min.js` | 337.4 KB | 运行时核心与 18 项常驻基座 |
| `dist/theme/modal-css.min.js` | 54.5 KB | 象牙/黑曜双主题全胶囊按钮样式（CSS AST 压缩，零 backdrop-filter） |
| `dist/versions/v6.5.1.min.js` | 1502.2 KB | 正式版离线回退快照 |
| `dist/versions/v5.2.0.min.js` | 1239.5 KB | 正式版离线回退快照 |
