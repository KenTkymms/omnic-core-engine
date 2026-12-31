# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine)

> 当前版本：**`v6.6.6`**（`experimental` 实验版 · `lab` 分支 · **标准语法压缩构建版（零混淆）** · 45 文件 / 34 引擎模块 / 2 回退快照）
> 兼容环境：SillyTavern（经典 ST / 云酒馆）、TauriTavern（老版 TT 与 TT 2.5+）

## 目录结构（`dist/engine/` 共 34 模块）

```text
omnic-core-engine/
├── manifest.json (0.4 KB)
├── dist/
│   ├── core.min.js (34.7 KB)
│   ├── releases.json (2.2 KB)
│   ├── cdn-cache-breaker.min.js (8.5 KB)
│   ├── char-debounce.min.js (5.3 KB)
│   ├── companion.min.js (9.5 KB)
│   ├── delete-undo.min.js (19.2 KB)
│   ├── diag.min.js (265.6 KB)
│   ├── eco-store.min.js (5.1 KB)
│   ├── edit-scroll.min.js (8.4 KB)
│   ├── event-gate.min.js (40.6 KB)
│   ├── extreme-peers.min.js (9.7 KB)
│   ├── extreme-table.min.js (21.8 KB)
│   ├── fetch-singleflight.min.js (4.0 KB)
│   ├── format-block-cache.min.js (8.0 KB)
│   ├── gen-sound.min.js (6.6 KB)
│   ├── hazard.min.js (112.1 KB)
│   ├── hidden-floor.min.js (32.5 KB)
│   ├── iframe-budget.min.js (13.0 KB)
│   ├── iframe-height-coalescer.min.js (6.5 KB)
│   ├── image-downscale.min.js (5.9 KB)
│   ├── legacy-host-accel.min.js (3.0 KB)
│   ├── panel.min.js (315.8 KB)
│   ├── plugin-scheduler.min.js (5.3 KB)
│   ├── preset-groups.min.js (36.3 KB)
│   ├── reasoning-regex-gate.min.js (10.0 KB)
│   ├── regex-panel-opt.min.js (6.0 KB)
│   ├── registry.min.js (25.3 KB)
│   ├── runtime.min.js (318.3 KB)
│   ├── save-coalesce.min.js (7.2 KB)
│   ├── save-gzip.min.js (4.0 KB)
│   ├── stream-takeover.min.js (16.1 KB)
│   ├── string-intern.min.js (9.2 KB)
│   ├── theme-css-guard.min.js (7.0 KB)
│   ├── ui-fold.min.js (122.8 KB)
│   ├── worldinfo-save-guard.min.js (6.0 KB)
│   └── worldinfo-scan-cache.min.js (7.2 KB)
└── dist/versions/ (2 槽正式版离线回退快照)
    ├── v5.1.0.min.js (1201.8 KB)
    └── v5.2.0.min.js (1239.5 KB)
```

## 运行时完整性校验（SHA-256 前 8 位）

| 模块 | 文件 | Hash |
|---|---|---|
| `diag` | `dist/engine/diag.min.js` | `f04e6ff2` |
| `uifold` | `dist/engine/ui-fold.min.js` | `ac151192` |
| `hazard` | `dist/engine/hazard.min.js` | `64cffac2` |
| `eg` | `dist/engine/event-gate.min.js` | `0e4a6286` |
| `panel` | `dist/engine/panel.min.js` | `c63e4a59` |

## 本版重点（v6.6.6 实验版）

- **标准语法压缩构建版（零混淆）**：使用 `esbuild` AST 级压缩与去注释。
- **离屏前端卡预算保活（`iframe-budget.min.js`）**：预算内原地保活（手机 7 / 桌面 16 槽），超预算按优先级脱水并留等高占位（满槽显示「点击恢复前端卡」），`blob:` 异步预缓存源码，单槽冷恢复不派发 `MESSAGE_UPDATED`；遇 TT 原生虚拟化 / ER / 超频 / 轻舟 / 砚台(`st-mate`) 休眠 100% 退让，并排除 `.stm-*` 小游戏浮窗 iframe。
- **Canary 12.26 贴底窗口护盾**：进房（`CHAT_CHANGED`）与删楼（`MESSAGE_DELETED`）后 1.2s 内跳过历史图片 DOM 改写与深卸载。
- **实测高度缓存 & 方向非对称预热**：实测 `offsetHeight` 按 `mesid` 缓存回填占位（400 上限，宽度变化 >20px 失效）；滚动方向 80px 滞回动态分配上下预热窗口。

## 历史回退快照

- **`v5.2.0`**（2026-12-30 · 正式版）：`dist/versions/v5.2.0.min.js`
- **`v5.1.0`**（2026-12-29 · 正式版）：`dist/versions/v5.1.0.min.js`

## 更新日志

- **`v6.6.6`** (2026-12-31)：v6.6.6 实验版（lab 分支 · 标准语法压缩构建版（零混淆） · 参考 TT Canary 2b17c96/cd11b4c/6bdbcf2 演进 + 7 家生态复检）：①新增懒加载离屏前端卡预算托管模块（iframe-budget.min.js）：预算内原地保活绝不移动 DOM（手机 7 / 桌面 16 槽），超预算按「可见 > 近期交互 > 最近入视口」脱水并留等高占位（滚回且满槽显示昼夜适配「点击恢复前端卡」按钮），首次发现 blob: 异步预缓存源码（4s 超时/2MB 上限/非 ready 绝不脱水），单槽冷恢复不派发 MESSAGE_UPDATED，兼容酒馆助手（.TH-render）与小白 X（.xiaobaix-iframe-wrapper）；遇 TT 原生虚拟化、TT ER（embedded_runtime_profile!=='off' 或 data-tt-runtime-slot-id）、超频、轻舟、砚台(st-mate) 休眠时 100% 退让，并排除 .stm-* 小游戏浮窗 iframe（适配 st-mate v1.1.48）；②Canary 12.26 贴底窗口护盾：CHAT_CHANGED / MESSAGE_DELETED 后 1.2s 内跳过历史图片 DOM 改写与深卸载；③实测高度按 mesid 缓存回填占位（400 上限，宽度变化 >20px 自动失效），替代纯公式估算；④滚动方向非对称预热（80px 滞回 + 总像素不变的 IO rootMargin 1.5s 冷却切换）；⑤吸收 TT 已移除 Panel Runtime 的有益靶点（保留 DOM 零破坏）：在 runtime/panel/hazard 三端同步对新版 TT 解锁 hiddenPanelCoalesce（仅老版 TT 开启 Panel Runtime 时让权），并为未选中隐藏 API 表单新增纯 CSS content-visibility:hidden 渲染隔离（排除 WebKit）；⑥lab 专属悬浮球口令解锁（更新后首次启动显示可拖拽 🔒 悬浮球，点击弹窗输入社区口令 SHA-256 校验，通过后立刻拉起引擎且本版不再提示）；⑦借鉴 Luker v2.11 纯前端优化（0 全局子树观察器）：切预设隐藏正则面板延迟刷新 + 正则编辑器 markdownOnly/promptOnly 同开预警、世界书关闭抽屉纯 CSS 隔离（避让 WorldbookEnhance/鸡尾酒）、灯箱关闭异步释放位图（仅 body childList）、genDoneReplyTop 补齐切 swipe 回顶、超宽代码块单块自动换行切换按钮。保留 v5.2.0 + v5.1.0 正式版离线回退快照。
