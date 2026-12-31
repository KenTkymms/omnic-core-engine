# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine)

> 当前版本：**`v6.5.1`**（`stable` 正式版 · `main` 分支 · **未压缩可读源码** · 44 文件 / 33 引擎模块 / 2 回退快照）
> 兼容环境：SillyTavern（经典 ST / 云酒馆）、TauriTavern（老版 TT 与 TT 2.5+）

## 目录结构（`dist/engine/` 共 33 模块）

```text
omnic-core-engine/
├── manifest.json (0.4 KB)
├── dist/
│   ├── core.min.js (58.0 KB)
│   ├── releases.json (1.8 KB)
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
│   ├── runtime.min.js (492.4 KB)
│   ├── save-coalesce.min.js (15.4 KB)
│   ├── save-gzip.min.js (8.3 KB)
│   ├── stream-takeover.min.js (33.3 KB)
│   ├── string-intern.min.js (25.3 KB)
│   ├── theme-css-guard.min.js (14.9 KB)
│   ├── ui-fold.min.js (195.2 KB)
│   ├── worldinfo-save-guard.min.js (11.9 KB)
│   └── worldinfo-scan-cache.min.js (14.7 KB)
└── dist/versions/ (2 槽正式版离线回退快照)
    ├── v5.1.0.min.js (1895.3 KB)
    └── v5.2.0.min.js (1352.8 KB)
```

## 运行时完整性校验（SHA-256 前 8 位）

| 模块 | 文件 | Hash |
|---|---|---|
| `diag` | `dist/engine/diag.min.js` | `5c486f3b` |
| `uifold` | `dist/engine/ui-fold.min.js` | `953a0722` |
| `hazard` | `dist/engine/hazard.min.js` | `2b30597b` |
| `eg` | `dist/engine/event-gate.min.js` | `6514e032` |
| `panel` | `dist/engine/panel.min.js` | `1c0a666d` |

## 本版重点（v6.5.1 正式版）

- **根治滑屏全页样式重算**：`st-oce-chat-scrolling` 仅在 `e6` 实际改写毒 CSS（`__OMNIC_E6_ACTIVE__`）时挂到 `<html>`，未开 `e6` 时仅挂 `#chat`（与 v5.2.0 一致）。
- **回调桌面/键鼠端阈值**：短聊免 `content-visibility: auto` `60→18` 楼，长聊尾窗保护 `24→6` 楼，IO 预热区 `2400px→900px`，`st-oce-desk-short` 切换加变化守卫。
- **旧楼回底收口改为严格空闲调度**：O(1) 零重排前置短路 + 3s 冷却 + `requestIdleCallback`（滚动重启或卸载立即取消）。
- **正式版回退快照更新**：更换为自包含 `v5.2.0` 与 `v5.1.0`（移除 `v6.4.0`）。

## 历史回退快照

- **`v5.2.0`**（2026-12-30 · 正式版）：`dist/versions/v5.2.0.min.js`
- **`v5.1.0`**（2026-12-29 · 正式版）：`dist/versions/v5.1.0.min.js`

## 更新日志

- **`v6.5.1`** (2026-12-31)：v6.5.1 正式版（热路径性能回归根治 + 回退快照切换为 v5.2.0 / v5.1.0）：①根治滑屏起手/停手全页 Style Recalc：st-oce-chat-scrolling 仅在极致项 e6（主题毒 CSS 重写器）实际改写过样式表（window.__OMNIC_E6_ACTIVE__）时才挂到根节点 <html>，未开 e6 时仅挂在 #chat（与 v5.2.0 一致），e7/e13 自动回落检查 #chat；②回调桌面/键鼠端 content-visibility: auto 至温和平衡档：短聊免虚拟化阈值 60→18 楼、长聊尾窗保护 24→6 楼、IntersectionObserver 预热区 2400px→900px，并为 st-oce-desk-short 增加变化守卫避免无谓 class 写入；③经典 ST / 未虚拟化 TT 停滚 1.18s 后旧楼收口改为 O(1) 零重排前置短路 + 3s 冷却 + requestIdleCallback 空闲调度（滚动重启立即取消、销毁时清理）；④正式版回退快照更换为自包含 v5.2.0 与 v5.1.0（移除 v6.4.0）。
