# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine)

> 当前版本：**`v6.6.8`**（`stable` 正式版 · `main` 分支 · **免口令 · 标准语法压缩构建版（零混淆）** · 45 文件 / 34 引擎模块 / 2 回退快照）
> 兼容环境：SillyTavern（经典 ST / 云酒馆）、TauriTavern（v2.5.1 / Canary 2026.12.30 / WebHost `web.zip` · Android / iOS / iPadOS / OHOS / Windows / macOS / Linux）

## 目录结构（`dist/engine/` 共 34 模块）

```text
omnic-core-engine/
├── manifest.json (0.4 KB)
├── dist/
│   ├── core.min.js (34.7 KB)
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
└── dist/versions/ (2 槽正式版自包含离线回退快照)
    ├── v6.5.1.min.js (1502.2 KB)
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

## 本版重点（v6.6.8 正式版）

- **免口令即装即用**：正式版已完全移除 Lab 社区口令门禁（`dist/core.min.js` 与 `origin/main` 一致，保留 `?omnic_ver=` 回退参数）。
- **标准语法压缩构建版（零混淆）**：全部 JS/CSS 均经 `esbuild` AST 级压缩与去注释，5 个懒加载模块 SHA-256[:8] 已同步回写 `runtime.min.js` 与本文档。
- **离屏前端卡预算保活（`iframe-budget.min.js`）**：预算内原地保活（iPhone `3/4` · iPad `4/5` · 安卓 `7` · 桌面 `16` 槽），超预算脱水留等高占位并支持 `blob:` 预缓存冷恢复；严格仅脱水 `visible === false`，保护 TT 编辑态；遇 TT 原生虚拟化/ER/超频/轻舟/砚台休眠 100% 退让。
- **iOS / iPadOS 防刷新护盾**：仅 iOS 显示独立卡片，联动离屏大图释放与滚屏防黑块护盾，纯光栅减负规则兼容 TT 虚拟化，切后台同步瘦身 + 跨房间校验的草稿自救横幅。
- **多端适配 & P0/P1/P2 修复**：TT `WebHost` / OHOS / Canary 12/26+ 原生图片懒加载让权 / `ttPanelRuntimeRemoved` 兼容 `20261227+` / 3 个只读 TT Agent 工具单例幂等注册；直接清理防崩闭环、iPhonie 保护与孤儿扫描驼峰归一化；热路径 `_isEditing` 短路缓存 + 遥测轻量 `scanQuickFindings()` + WebKit 按需 `sampleRafBurst()` + X 光「📋 复制给 AI」脱敏报告。

## 历史回退快照

- **`v6.5.1`**（2026-12-31 · 正式版）：`dist/versions/v6.5.1.min.js`（自包含，含全部 33 模块）
- **`v5.2.0`**（2026-12-30 · 正式版）：`dist/versions/v5.2.0.min.js`（自包含，与 `origin/main` 字节一致）

## 更新日志

- **`v6.6.8`** (2027-01-01)：v6.6.8 正式版（main 分支 · 免口令 · 标准语法压缩构建版（零混淆） · 汇总 v6.5.1→v6.6.8 全量升级并对齐 TauriTavern v2.5.1 / Canary 2026.12.30 / WebHost）：①新增离屏前端卡预算保活模块（iframe-budget.min.js）：预算内原地保活绝不移动 DOM（iPhone 3/4 · iPad 4/5 · 安卓 7 · 桌面 16 槽），超预算按优先级脱水留等高占位并支持 blob: 预缓存冷恢复，遇 TT 虚拟化/ER/超频/轻舟/砚台休眠 100% 退让；②新增 iOS / iPadOS 防刷新护盾专属卡片（仅 iOS 显示，联动离屏大图释放与滚屏防黑块护盾，兼容 TT 虚拟化纯光栅减负，切后台同步瘦身 + 跨房间校验的草稿自救横幅）；③多端适配与底座升级：TT WebHost (web.zip) 识别、OHOS 无原生后台服务保留静音保活、Canary 12/26+ 原生图片懒加载让权、ttPanelRuntimeRemoved 兼容 20261227+、3 个只读 TT Agent 工具单例幂等注册、施密特双层迟滞 + 实测高度 mesid 缓存 + 方向非对称预热 + 4ms 恢复预算；④P0 直接清理防崩闭环（严格 directNoBackup 零备份/零 Blob/零思维链下载、低内存分块构建跳过 structuredClone 与撤回栈）与 iPhonie 保护/孤儿扫描驼峰归一化；⑤体验增强与热路径根治：流式断线半截回复抢救、WebKit 流式 18s/22s 弱网感知、编辑态浮层静音（O(1) 短路 + 200ms 缓存 + 节流内探测）、聊天体积 X 光「复制给 AI」脱敏报告、轻量 scanQuickFindings() 切页零卡顿、WebKit 按需 rAF 采样、样式表路径点按展开。正式版免口令即装即用，保留自包含离线回退快照 v6.5.1 与 v5.2.0。
