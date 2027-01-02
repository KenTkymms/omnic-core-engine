# 智械核芯 · 星仪引擎（omnic-core-engine）

- 当前版本：**v6.7.7 LAB（experimental）** · 更新日期：2027-01-02
- 构建形式：**标准语法 AST 压缩构建版（零混淆、零代码注释）**（esbuild AST 级压缩，无控制流平坦化 / 无字符串加密）
- 访问说明：含 `lab` 分支口令门禁（`dist/core.min.js`），基于 v6.7.6 LAB（v6.7.5 `main`）构建，兼容新老版本 TauriTavern（含 v2.5.1 / Canary）、经典 SillyTavern 与远程云酒馆
- 离线回退快照：`v6.5.1.min.js`、`v5.2.0.min.js`（`dist/versions/`）
- 发行包总大小：**4.33 MB**

## v6.7.7 更新要点

v6.7.7 LAB（experimental 分支 · 基于 v6.7.6 LAB · 标准语法 AST 压缩构建版（零混淆、零代码注释） · 含口令门禁 · 严格 0 侵入）：①【P0：e21 云端保存 Gzip 过度熔断修复 + 本地 ST 隐藏】save-gzip.min.js 仅在 415/501 时立刻熔断并明文回退，400/500 连续 2 次触发才熔断（成功清零）；401/403/404/413/429/502/503 原样返回不熔断不重发，网络 catch 异常直接抛出不锁死会话不重复落盘；panel.min.js 对本地/局域网经典 ST 与 TT 均隐藏 e21（仅远程云酒馆显示）；②【P1：4 项避让与孤儿清理白名单补全】extreme-peers.min.js 补齐 ST-Read-Delta（含纯前端大小写无关脚本/扩展名探测）→ e8、st-sync → e21（含 save-gzip 运行期旁路）、ST-Manual-Saver → e5；runtime.min.js Qo() 补齐 ST-TT-Patch（yusora_st_tt_patch.swipeGestureGuard）只读避让并联动 panel.min.js guardSwipeRegen；diag.min.js 三处本地存储保护正则补齐 st[-_]read[-_]delta\.、st[-_]sync[-_](?:disabled|ns) 与 omnic_dc_auth_ver；③【P2：guardSwipeRegen 零 touchmove 滑动防误触】仅使用被动 touchstart + touchend + touchcancel（零 touchmove 热路径开销），限定在 #chat .mes 内拦截明显竖滑与真实可横滚 pre/code/table/iframe/[data-oce-scroll-x='1'] 容器上的误触 swiped-left/swiped-right，严格避让 st-mate 与 ST-TT-Patch；已按审计结论排除 .last_mes 强锚点稳帧与 e11 分词估测；④【二次源码审计 5 项修复】runtime.min.js 补齐 iOS WebKit Text 节点（nodeType===3）归一化（guardSwipeRegen 与 _kaCapClick），修复无 <pre> 包裹的行内 <code> 误向上穿透 .mes_text/.mes_block；hazard.min.js 保留 iOS AudioContext interrupted 状态并仅 resume() 不重建 AudioContext/Audio，stream→WAV 回退前重置 retryCount=0，并与 runtime.min.js _kaShared 共享 audioSession='ambient' 所有权（_asOwned/_asPrev/_asWrote）；diag.min.js 补齐 omnic_dc_auth_ver 保护；⑤【完整继承 v6.7.6 LAB 与 v6.7.5 全部功能】保留新手 3 步速通引导（纯懒加载于 panel.min.js）、LAB 口令门禁、TT 通知避让与音频保活双保险拆分、MediaStreamDestination 静音无限流 + 16044B WAV 回退及 v6.5.1 + v5.2.0 离线回退快照。

## 5 个懒加载模块校验哈希（SHA-256 前 8 位）

| 模块 | 文件 | 体积 | SHA-256[:8] |
|---|---|---|---|
| `diag` | `dist/engine/diag.min.js` | 281.8 KB | `5347ae9b` |
| `uifold` | `dist/engine/ui-fold.min.js` | 135.7 KB | `aac1ad19` |
| `hazard` | `dist/engine/hazard.min.js` | 128.2 KB | `a20747e7` |
| `eg` | `dist/engine/event-gate.min.js` | 40.5 KB | `9d168df8` |
| `panel` | `dist/engine/panel.min.js` | 332.7 KB | `c784ff06` |

## 核心产物说明

| 文件 | 体积 | 说明 |
|---|---|---|
| `dist/core.min.js` | 42.3 KB | 入口路由与 lab 口令门禁 / 离线回退切换 |
| `dist/engine/runtime.min.js` | 348.3 KB | 运行时核心与 18 项常驻基座（含零 touchmove 滑动防误触与 ST-TT-Patch 避让） |
| `dist/theme/modal-css.min.js` | 54.5 KB | 象牙/黑曜双主题全胶囊按钮样式（CSS AST 压缩，零 backdrop-filter） |
| `dist/versions/v6.5.1.min.js` | 1502.2 KB | 正式版离线回退快照 |
| `dist/versions/v5.2.0.min.js` | 1239.5 KB | 正式版离线回退快照 |
