# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine)

> 当前版本：**`v6.6.7`**（`experimental` 实验版 · `lab` 分支 · **标准语法压缩构建版（零混淆）** · 45 文件 / 34 引擎模块 / 2 回退快照）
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
│   ├── diag.min.js (277.5 KB)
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
│   ├── iframe-budget.min.js (13.5 KB)
│   ├── iframe-height-coalescer.min.js (6.5 KB)
│   ├── image-downscale.min.js (5.9 KB)
│   ├── legacy-host-accel.min.js (3.0 KB)
│   ├── panel.min.js (323.3 KB)
│   ├── plugin-scheduler.min.js (5.3 KB)
│   ├── preset-groups.min.js (37.8 KB)
│   ├── reasoning-regex-gate.min.js (10.0 KB)
│   ├── regex-panel-opt.min.js (6.9 KB)
│   ├── registry.min.js (25.5 KB)
│   ├── runtime.min.js (331.0 KB)
│   ├── save-coalesce.min.js (7.2 KB)
│   ├── save-gzip.min.js (4.0 KB)
│   ├── stream-takeover.min.js (16.1 KB)
│   ├── string-intern.min.js (9.2 KB)
│   ├── theme-css-guard.min.js (7.0 KB)
│   ├── ui-fold.min.js (131.4 KB)
│   ├── worldinfo-save-guard.min.js (6.0 KB)
│   └── worldinfo-scan-cache.min.js (7.2 KB)
└── dist/versions/ (2 槽正式版离线回退快照 · 未改动)
    ├── v5.1.0.min.js (1202.7 KB)
    └── v5.2.0.min.js (1240.4 KB)
```

## 运行时完整性校验（SHA-256 前 8 位）

| 模块 | 文件 | Hash |
|---|---|---|
| `diag` | `dist/engine/diag.min.js` | `47feec61` |
| `uifold` | `dist/engine/ui-fold.min.js` | `7e5c5f7d` |
| `hazard` | `dist/engine/hazard.min.js` | `a306bce6` |
| `eg` | `dist/engine/event-gate.min.js` | `95189996` |
| `panel` | `dist/engine/panel.min.js` | `d989470a` |

## 本版重点（v6.6.7 实验版）

- **标准语法压缩构建版（零混淆）**：使用 `esbuild` AST 级压缩与去注释。
- **P0 直接清理防崩闭环**：严格 `directNoBackup` 零备份 / 零 Blob / 零思维链下载；低内存分块构建跳过 `structuredClone` 与内存撤回栈；移动端 60 楼让帧、iOS 8s `revokeObjectURL`。
- **P0 孤儿扫描与 iPhonie 护盾**：全量保护 `iphonie` / `st-iphonie-sync:*`；驼峰/短横线/下划线归一化消除 `stTtsDialogue`、`bakemonoMemory` 误报；补齐 `styleSheets` / `extensionManifests` 与深度 4 DOM 探针。
- **iOS / iPadOS 防刷新专属护盾**：仅 iOS 显示独立卡片，默认联动离屏大图释放与滚屏防黑块护盾；切后台同步瘦身闭合抽屉图片与前端卡（iPhone 3 / iPad 4 槽）；单键草稿防刷新自救横幅。
- **多端兼容与零侵入增强**：TT `WebHost` (`web.zip`) 识别、OHOS 无原生后台服务保留静音保活、Canary 12/26+ 原生图片懒加载自动退让、`ttPanelRuntimeRemoved` 阈值对齐 `20261227`、3 个只读 TT Agent 工具单例幂等注册；WebKit 流式弱网感知（18s 首字 / 22s 断流）；编辑态浮层静音；聊天体积 X 光「📋 复制给 AI」脱敏报告；样式表路径点按展开；VRAM / 旧 Agent / iOS ER 智能体检建议。

## 历史回退快照

- **`v5.2.0`**（2026-12-30 · 正式版）：`dist/versions/v5.2.0.min.js`
- **`v5.1.0`**（2026-12-29 · 正式版）：`dist/versions/v5.1.0.min.js`

## 更新日志

- **`v6.6.7`** (2027-01-01)：v6.6.7 实验版（lab 分支 · 标准语法压缩构建版（零混淆） · 对齐 TauriTavern v2.5.1 & Canary 2026.12.30 & WebHost 多端全覆盖 + Checklist 10 项全量落地）：①【P0】直接清理防崩闭环（strict directNoBackup 零备份/零 Blob/零思维链下载、低内存分块构建跳过 structuredClone 与内存撤回栈、移动端 60 楼让帧、iOS 8s revokeObjectURL）；②【P0】iPhonie 全量保护与孤儿扫描驼峰/短横线/下划线归一化（修复 stTtsDialogue、bakemonoMemory 等活跃插件误报，补 styleSheets/extensionManifests 与深度 4 探针）；③【P1】iOS / iPhone 防刷新护盾专属卡片（仅 iOS 显示，联动离屏大图释放与滚屏防黑块护盾）、切后台即时同步瘦身与草稿自救横幅、iPad/iPhone 前端卡驻留预算分级（3/4 槽）、WebKit 组合内存代理阈值与按需 rAF 采样 + 硬件估算档位；④【P1】多渠道适配（TauriTavern WebHost web.zip 识别、OHOS 无原生后台服务保留静音保活、Canary 12/26+ 原生图片懒加载自动让权、ttPanelRuntimeRemoved 兼容 20261227+、3 个只读 TT Agent 工具单例幂等注册）；⑤【P1】WebKit 无 Network Information API 时切换零劫持流式弱网感知（首字 18s / 断流 22s 软提醒），编辑态全面静音浮层（tripleTapEdit/草稿恢复/键盘收起/续读胶囊）；⑥【P2】聊天体积 X 光「📋 复制给 AI」脱敏报告（含 Top 10 楼层）、样式表路径点按展开、动图悬浮球/高清原图/旧 Agent 残留/iOS ER 高卡数智能体检建议。保留 v5.2.0 + v5.1.0 正式版离线回退快照。
