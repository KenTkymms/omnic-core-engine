# 智械核芯 · 星仪引擎（omnic-core-engine）

- 当前版本：**v6.7.1（stable 正式版）** · 更新日期：2027-01-01
- 构建形式：**标准语法 AST 压缩构建版（零混淆、零代码注释）**（esbuild AST 级压缩，无控制流平坦化 / 无字符串加密）
- 访问说明：无口令门禁（`main` 正式分支），兼容新老版本 TauriTavern（含 v2.5.1 / Canary）与经典 SillyTavern
- 离线回退快照：`v6.5.1.min.js`、`v5.2.0.min.js`（`dist/versions/`）
- 发行包总大小：**4.27 MB**

## v6.7.1 更新要点

v6.7.1 正式版（main 分支 · 标准语法 AST 压缩构建版（零混淆、零代码注释） · 无口令）：①【修复】applyInPlace 剥离刷卡防回涨死代码 bug——diag.min.js 移除 reload 判定 ft 中多余的 "swipes" in S || "swipe_id" in S，改为仅在改动 variables/variables_initialized 或正文 mes（mesChangedFloors > 0 / _mesPatched）时调用 reloadCurrentChat()，纯刷卡/旧思维链清理直接原地走「不重载防回涨」分支，消除背景整页刷新、显著缩短 iOS 清理耗时并避免重载把刚剥离的刷卡槽位补回内存；②【补充修复】同步修复不重载分支的 .swipes-counter 原地更新条件——由 qe > 0 && !("swipes" in t[qe]) 扩至 qe >= 0 && (!("swipes" in t[qe]) || length <= 1)，确保保留 1 个激活槽位的近楼也同步显示 1/1；③【文案对齐】未重载告警文案收窄为「已改动 variables 但未重载聊天」，undoLastClean() 仍保留重载以恢复刷卡控件；④ 完整继承 v6.7.0 全部修复与全胶囊按钮体系（Ot() 确认签名去 backupReasoning/exportMvuSidecar、_scanMediaAudit() 精准动图探测、e21 晚加载旁路、RedBird 保护、主页直达 12s 超时锁与核心基座 18 项）。保留 v6.5.1 + v5.2.0 正式版离线回退快照。

## 5 个懒加载模块校验哈希（SHA-256 前 8 位）

| 模块 | 文件 | 体积 | SHA-256[:8] |
|---|---|---|---|
| `diag` | `dist/engine/diag.min.js` | 281.0 KB | `ba1523ef` |
| `uifold` | `dist/engine/ui-fold.min.js` | 132.7 KB | `b08f63fb` |
| `hazard` | `dist/engine/hazard.min.js` | 112.1 KB | `200d9456` |
| `eg` | `dist/engine/event-gate.min.js` | 40.5 KB | `8966be26` |
| `panel` | `dist/engine/panel.min.js` | 319.7 KB | `5dfd2dd1` |

## 核心产物说明

| 文件 | 体积 | 说明 |
|---|---|---|
| `dist/core.min.js` | 34.7 KB | 正式版入口路由（无口令）/ 离线回退切换 |
| `dist/engine/runtime.min.js` | 337.4 KB | 运行时核心与 18 项常驻基座 |
| `dist/theme/modal-css.min.js` | 54.1 KB | 象牙/黑曜双主题全胶囊按钮样式（CSS AST 压缩，零 backdrop-filter） |
| `dist/versions/v6.5.1.min.js` | 1502.2 KB | 正式版离线回退快照 |
| `dist/versions/v5.2.0.min.js` | 1239.5 KB | 正式版离线回退快照 |
