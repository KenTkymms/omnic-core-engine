# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine)

> 当前版本：**`v6.6.9`**（`stable` 正式版 · `main` 分支 · **标准语法压缩构建版（零混淆）** · 无口令 · 34 引擎模块 / 2 离线回退快照）
> 兼容环境：SillyTavern（经典 ST / 云酒馆）、TauriTavern（v2.5.1 / Canary 2026.12.30 / WebHost `web.zip` · Android / iOS / iPadOS / OHOS / Windows / macOS / Linux）

## 目录结构

```text
omnic-core-engine/
├── manifest.json (0.4 KB)
├── dist/
│   ├── core.min.js (34.7 KB)
│   ├── releases.json (2.5 KB)
│   ├── settings/
│   │   ├── releases.json (2.5 KB)
│   │   └── releases.min.js (2.4 KB)
│   ├── theme/
│   │   └── modal-css.min.js (46.9 KB)
│   ├── engine/ (34 模块)
│   │   ├── cdn-cache-breaker.min.js (8.5 KB)
│   │   ├── char-debounce.min.js (5.3 KB)
│   │   ├── companion.min.js (9.5 KB)
│   │   ├── delete-undo.min.js (19.2 KB)
│   │   ├── diag.min.js (280.4 KB)
│   │   ├── eco-store.min.js (5.1 KB)
│   │   ├── edit-scroll.min.js (8.4 KB)
│   │   ├── event-gate.min.js (40.5 KB)
│   │   ├── extreme-peers.min.js (11.0 KB)
│   │   ├── extreme-table.min.js (21.7 KB)
│   │   ├── fetch-singleflight.min.js (4.0 KB)
│   │   ├── format-block-cache.min.js (8.0 KB)
│   │   ├── gen-sound.min.js (6.6 KB)
│   │   ├── hazard.min.js (112.1 KB)
│   │   ├── hidden-floor.min.js (32.5 KB)
│   │   ├── iframe-budget.min.js (13.6 KB)
│   │   ├── iframe-height-coalescer.min.js (6.5 KB)
│   │   ├── image-downscale.min.js (5.9 KB)
│   │   ├── legacy-host-accel.min.js (3.0 KB)
│   │   ├── panel.min.js (321.4 KB)
│   │   ├── plugin-scheduler.min.js (5.3 KB)
│   │   ├── preset-groups.min.js (38.1 KB)
│   │   ├── reasoning-regex-gate.min.js (10.0 KB)
│   │   ├── regex-panel-opt.min.js (6.9 KB)
│   │   ├── registry.min.js (25.5 KB)
│   │   ├── runtime.min.js (337.3 KB)
│   │   ├── save-coalesce.min.js (7.2 KB)
│   │   ├── save-gzip.min.js (4.0 KB)
│   │   ├── stream-takeover.min.js (16.1 KB)
│   │   ├── string-intern.min.js (9.2 KB)
│   │   ├── theme-css-guard.min.js (7.0 KB)
│   │   ├── ui-fold.min.js (132.7 KB)
│   │   ├── worldinfo-save-guard.min.js (6.0 KB)
│   │   ├── worldinfo-scan-cache.min.js (7.2 KB)
│   └── versions/ (2 离线回退快照)
│       ├── v6.5.1.min.js (1502.2 KB)
│       └── v5.2.0.min.js (1239.5 KB)
└── README.md
```

## 运行时完整性校验（SHA-256 前 8 位）

| 模块 | 文件 | Hash |
| --- | --- | --- |
| `diag` | `dist/engine/diag.min.js` | `ad39b334` |
| `uifold` | `dist/engine/ui-fold.min.js` | `5b8f4989` |
| `hazard` | `dist/engine/hazard.min.js` | `755fa879` |
| `eg` | `dist/engine/event-gate.min.js` | `4c0c423d` |
| `panel` | `dist/engine/panel.min.js` | `b5bd5e9f` |

## 8 大协同避让项目

1. 轻舟（ST-LightBoat）
2. TavernSprint
3. WorldbookEnhance
4. 超频引擎（ST-Overclocking-Engine）
5. 柏宝箱（baibaitt）
6. 鸡尾酒（cocktail / cocktail-plus）
7. 砚台（st-mate v1.1.56）
8. 红鸟工具箱（SillyTavern-RedBird-Tools）— 全链路避让 + 一键清缓存 / 孤儿扫描 / 聊天透视保护白名单

## 本版重点（v6.6.9 正式版）

- **P0 主页「最近聊天」直达**：捕获阶段零侵入监听，消除经典 ST 切换非上次激活聊天时的双次加载；TT v2.5+/Canary、柏宝箱、砚台首页与红鸟三栏自动让权；严格放行子按钮并支持失败回滚与防连点锁。
- **P1 长聊防弹键盘补强**：`CHAT_LOADED` 回调同步刷新触摸端 `Zr` 窗口，覆盖加载超 1.1s 时的自动聚焦误弹。
- **红鸟工具箱（#8）全链路避让与白名单**：覆盖 `runtime` / `extreme-peers` / `ui-fold` / `preset-groups`，并在 `diag.min.js` 的一键清缓存（`hn`）、单键删除（`D`）、导出分类（`Mt`）、孤儿扫描（`scanOrphanStorage`）、聊天透视（`Hn`）、协同检测（`scanPlugins`）与事件归属（`qr`）中全部加白保护。
- **面板排版与字体高度宽度统一**：`modal-css.min.js` 建立 `--om-font-sans` / `--om-font-mono` 双字体令牌与统一 5 级字号体系，规范所有按钮（`.omnic-btn` / `.is-sm` / `.is-xs`）、折叠头、KPI 卡片、栅格宽度与代码文本框，扁平化孤儿回收站嵌套边框并升级滑块步进圆钮（零 `backdrop-filter`）。

## 历史回退快照

- **`v6.5.1`**（`dist/versions/v6.5.1.min.js` · 1502.2 KB）
- **`v5.2.0`**（`dist/versions/v5.2.0.min.js` · 1239.5 KB）
