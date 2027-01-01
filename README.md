# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine)

> 当前版本：**`v6.6.8`**（`experimental` 实验版 · `lab` 分支 · **未压缩私有源码（开发留档）** · 45 文件 / 34 引擎模块 / 2 回退快照）
> 兼容环境：SillyTavern（经典 ST / 云酒馆）、TauriTavern（v2.5.1 / Canary 2026.12.30 / WebHost `web.zip` · Android / iOS / iPadOS / OHOS / Windows / macOS / Linux）

## 目录结构（`dist/engine/` 共 34 模块）

```text
omnic-core-engine/
├── manifest.json (0.4 KB)
├── dist/
│   ├── core.min.js (42.2 KB)
│   ├── releases.json (2.5 KB)
│   ├── cdn-cache-breaker.min.js (8.5 KB)
│   ├── char-debounce.min.js (5.3 KB)
│   ├── companion.min.js (9.5 KB)
│   ├── delete-undo.min.js (19.2 KB)
│   ├── diag.min.js (279.5 KB)
│   ├── eco-store.min.js (5.1 KB)
│   ├── edit-scroll.min.js (8.4 KB)
│   ├── event-gate.min.js (40.5 KB)
│   ├── extreme-peers.min.js (9.7 KB)
│   ├── extreme-table.min.js (21.7 KB)
│   ├── fetch-singleflight.min.js (4.0 KB)
│   ├── format-block-cache.min.js (8.0 KB)
│   ├── gen-sound.min.js (6.6 KB)
│   ├── hazard.min.js (112.1 KB)
│   ├── hidden-floor.min.js (32.5 KB)
│   ├── iframe-budget.min.js (13.6 KB)
│   ├── iframe-height-coalescer.min.js (6.5 KB)
│   ├── image-downscale.min.js (5.9 KB)
│   ├── legacy-host-accel.min.js (3.0 KB)
│   ├── panel.min.js (324.2 KB)
│   ├── plugin-scheduler.min.js (5.3 KB)
│   ├── preset-groups.min.js (37.8 KB)
│   ├── reasoning-regex-gate.min.js (10.0 KB)
│   ├── regex-panel-opt.min.js (6.9 KB)
│   ├── registry.min.js (25.5 KB)
│   ├── runtime.min.js (331.2 KB)
│   ├── save-coalesce.min.js (7.2 KB)
│   ├── save-gzip.min.js (4.0 KB)
│   ├── stream-takeover.min.js (16.1 KB)
│   ├── string-intern.min.js (9.2 KB)
│   ├── theme-css-guard.min.js (7.0 KB)
│   ├── ui-fold.min.js (131.8 KB)
│   ├── worldinfo-save-guard.min.js (6.0 KB)
│   └── worldinfo-scan-cache.min.js (7.2 KB)
└── dist/versions/ (2 槽正式版离线回退快照 · 与 cf4ee29 字节一致)
    ├── v5.1.0.min.js (1201.8 KB)
    └── v5.2.0.min.js (1239.5 KB)
```

## 运行时完整性校验（SHA-256 前 8 位）

| 模块 | 文件 | Hash |
|---|---|---|
| `diag` | `dist/engine/diag.min.js` | `2865b538` |
| `uifold` | `dist/engine/ui-fold.min.js` | `019da299` |
| `hazard` | `dist/engine/hazard.min.js` | `0324defb` |
| `eg` | `dist/engine/event-gate.min.js` | `198e0f37` |
| `panel` | `dist/engine/panel.min.js` | `2e49738c` |

## 本版重点（v6.6.8 实验版）

- **标准语法压缩构建版（零混淆）**：使用 `esbuild` AST 级压缩与去注释。
- **P0 修复 iOS 引擎页白屏崩溃**：移除 `panel.min.js` 中误将字符串 `fe` 当函数调用的 Bug，并同步 TT 原生托管提示文案。
- **P0 修复滚屏/触屏热路径卡顿**：`ui-fold.min.js` 中 `_isEditing` 改为 O(1) 短路 + 200ms 缓存 + `#chat` 局部单节点探测，移入 `onScroll` 250ms 节流与 `scrollDismissKeyboard` 焦点判定之后；`_srToken` 非字符串兜底读取补 400ms 节流。
- **P1 遥测切页零卡顿 + WebKit 按需采样**：新增轻量 `scanQuickFindings()` 替代切页重扫 `buildExportReport()`；`sampleRafBurst()` 解除 `!en` 限制，默认关闭飞行记录仪时也能完成按需帧采样。
- **P1 `iframe-budget` 后台护盾修正**：`syncHibernateOffscreen()` 严格仅脱水 `visible === false` 卡片，补齐 TT 编辑选择器，回前台自动 `reconcile()`。
- **P2 细节收口**：iOS 防刷新纯光栅减负兼容 TT 虚拟化、iOS 草稿自救横幅核对聊天 Key、`hasTtNativeLazyMedia` 联动 `ttPanelRuntimeRemoved` 兜底无版本号 Canary。

## 历史回退快照

- **`v5.2.0`**（2026-12-30 · 正式版）：`dist/versions/v5.2.0.min.js`
- **`v5.1.0`**（2026-12-29 · 正式版）：`dist/versions/v5.1.0.min.js`

## 更新日志

- **`v6.6.8`** (2027-01-01)：v6.6.8 实验版（lab 分支 · 标准语法压缩构建版（零混淆） · 紧急修复 v6.6.7 全量审计 6 项问题）：①【P0 致命】修复 iPhone/iPad 打开「引擎」页白屏崩溃（panel.min.js renderPanel 内误把环境字符串 fe 当 _fmtStatus 调用），并区分 TT 虚拟化/沙盒接管文案；②【P0 热路径卡顿】修复 ui-fold.min.js _isEditing(doc) 置于 readPosMemory.onScroll 250ms 节流前与 scrollDismissKeyboard touchstart 焦点检查前导致每帧全文档扫描的问题，内部改为 O(1) activeElement/body.tt-mobile-editing 短路 + 200ms 缓存 + #chat 局部 querySelector，并为 _srToken 非字符串兜底读取补 400ms 节流；③【P1】修复切入「遥测」页误调重型 buildExportReport()（含全页 auditCss）导致的卡顿，新增零样式表扫描的轻量 scanQuickFindings()，并解除 _sampleRafBurst() 被飞行记录仪开关 (!en) 拦死的限制；④【P1】修复 iframe-budget.min.js 切后台 syncHibernateOffscreen() 把 visible===null 未探测卡片误脱水的问题（改为严格 visible===false），补齐 TT 编辑框选择器（#curEditTextarea/.tt-codemirror-editor/.mes.is-editing），并在回前台时触发 reconcile()；⑤【P2】放开 iOS 防刷新护盾纯光栅减负规则（backdrop-filter/shadow/filter/will-change）对 TT 虚拟化历史楼层的兼容，_checkIosRescueBanner() 补齐跨房间 key 校验防止串房提示，fm() 中 hasTtNativeLazyMedia 联动 ttPanelRuntimeRemoved 兜底无 version 字符串的 Canary 12/27+。保留 v5.2.0 + v5.1.0 正式版离线回退快照（与 cf4ee29 字节一致）。
