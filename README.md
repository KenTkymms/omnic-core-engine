# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine)

> 当前版本：**`v6.5.0`**（`stable` 正式版 · `main` 分支 · **未压缩可读源码** · 44 文件 / 33 引擎模块 / 2 回退快照）
> 兼容环境：SillyTavern（经典 ST / 云酒馆）、TauriTavern（老版 TT 与 TT 2.5+）

## 目录结构（`dist/engine/` 共 33 模块）

```text
omnic-core-engine/
├── manifest.json (0.4 KB)
├── dist/
│   ├── core.min.js (58.0 KB)
│   ├── releases.json (2.0 KB)
│   ├── cdn-cache-breaker.min.js (17.3 KB)
│   ├── char-debounce.min.js (15.3 KB)
│   ├── companion.min.js (20.3 KB)
│   ├── delete-undo.min.js (33.6 KB)
│   ├── diag.min.js (436.1 KB)
│   ├── eco-store.min.js (10.3 KB)
│   ├── edit-scroll.min.js (22.8 KB)
│   ├── event-gate.min.js (96.1 KB)
│   ├── extreme-peers.min.js (15.0 KB)
│   ├── extreme-table.min.js (37.5 KB)
│   ├── fetch-singleflight.min.js (8.4 KB)
│   ├── format-block-cache.min.js (17.7 KB)
│   ├── gen-sound.min.js (17.1 KB)
│   ├── hazard.min.js (229.5 KB)
│   ├── hidden-floor.min.js (66.7 KB)
│   ├── iframe-height-coalescer.min.js (13.5 KB)
│   ├── image-downscale.min.js (11.6 KB)
│   ├── legacy-host-accel.min.js (6.0 KB)
│   ├── panel.min.js (391.9 KB)
│   ├── plugin-scheduler.min.js (11.4 KB)
│   ├── preset-groups.min.js (71.6 KB)
│   ├── reasoning-regex-gate.min.js (20.6 KB)
│   ├── regex-panel-opt.min.js (12.4 KB)
│   ├── registry.min.js (46.9 KB)
│   ├── runtime.min.js (490.9 KB)
│   ├── save-coalesce.min.js (15.4 KB)
│   ├── save-gzip.min.js (8.3 KB)
│   ├── stream-takeover.min.js (33.3 KB)
│   ├── string-intern.min.js (25.3 KB)
│   ├── theme-css-guard.min.js (14.5 KB)
│   ├── ui-fold.min.js (195.2 KB)
│   ├── worldinfo-save-guard.min.js (11.9 KB)
│   └── worldinfo-scan-cache.min.js (14.7 KB)
└── dist/versions/ (2 槽离线回退快照)
    ├── v5.1.0.min.js (1895.3 KB)
    └── v6.4.0.min.js (1628.6 KB)
```

## 运行时完整性校验（SHA-256 前 8 位）

| 模块 | 文件 | Hash |
|---|---|---|
| `diag` | `dist/engine/diag.min.js` | `9b27cc8a` |
| `uifold` | `dist/engine/ui-fold.min.js` | `bbb2df98` |
| `hazard` | `dist/engine/hazard.min.js` | `8df7d68f` |
| `eg` | `dist/engine/event-gate.min.js` | `ebaf5ba1` |
| `panel` | `dist/engine/panel.min.js` | `844dd693` |

## 本版重点（v6.5.0 正式版）

- **全量 0 侵入底座 + 17 项核心基座**：默认不劫持 `window.fetch`、不改宿主原型、无后台轮询；包含回底尾窗收口、桌面滚轮抗闪白阈值、思考链重复锚点 ID 净化等。
- **7 家生态插件协同避让与误报清零**：精准识别运行态与禁用列表（修复「鸡尾酒+」等残留配置误报）。
- **遥测、探测中心与脱敏导出**：重构「运行环境与插件协同状态」与「探测中心」排版；新增「孤儿残留扫描清单」导出与「复制给 AI」（100% 脱敏 Markdown 报告）。
- **移动端 TT 下载 / 剪贴板 / 选文件兜底**：三处导出未确认落盘时内联展开可复制文本框；`_oceCopy` 降级 `execCommand('copy')`；选文件统一挂接 DOM。
- **独立专区「❗极致加速(入侵行为)」**：默认全关，仅在玩不动时按需开启，内置 6 态状态机、三级风险确认闸与三道全局保险丝。
- **v5.1.0 → v6.5.0 升级说明**：已为 `runtime.min.js` 与 `panel.min.js` 的静态 `./registry.min.js` 导入添加 `?v=6.5.0` 缓存破除参数，修复旧版缓存导致的 ESM 导出缺失错误；同时修正正式渠道回退顺序与版本列表排序，消除冷启动截断告警。

## 历史回退快照

- **`v5.1.0`**（2026-12-29 · 正式版）：`dist/versions/v5.1.0.min.js`
- **`v6.4.0`**（2026-12-31 · 全生态）：`dist/versions/v6.4.0.min.js`

## 更新日志

- **`v6.5.0`** (2026-12-31)：v6.5.0 正式版（main 分支 · 未压缩可读源码 · 全生态审计收口与正式版升级兼容修复）：①升级防白屏修复：为 runtime.min.js 与 panel.min.js 静态导入 ./registry.min.js 补齐 ?v=6.5.0 缓存破除参数，避免从 v5.1.0 升级时命中旧版缓存抛 ESM 导出错误；②正式渠道回退与排序修复：core.min.js fallbackStableBoot 跳过已失败的 latest 直达 v5.1.0 快照，恢复栏与面板版本切换列表均按「主版本/当前版本 → 版本号降序」排列（v6.5.0 正式 → v6.4.0 全生态 → v5.1.0 正式）；③精简 releases.json 对齐 main 清单格式（含 versions 与 fileBase），消除冷启动截断告警；④集成 v6.4.x 全量成果：默认全量 0 侵入底座与 17 项核心基座、7 家生态插件协同避让与误报清零、统一 3 行状态格式、重构遥测与探测中心、隐藏楼直达、孤儿扫描脱敏导出与复制给 AI、移动端 TT 下载/剪贴板/选文件兜底、以及默认全关的独立专区「❗极致加速(入侵行为)」。保留 v6.4.0（全生态）与 v5.1.0（正式版）离线回退快照。
