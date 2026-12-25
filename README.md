# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v3.8.2 LAB`

> **实验室分支（`lab`）** · 基于 `v3.8.1` 正式版递增测试（面板哈希 `40678712` · **67 项**开关 · 默认关闭黑匣子诊断）

面向 **SillyTavern（ST）** 与 **TauriTavern（TT）** 桌面端及移动端的零侵入高性能流畅引擎。

## 模块化分层结构 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与防黑屏切换加载器（带并发锁）
├── releases.json             # 通道、版本号与回退快照清单
├── engine/
│   ├── runtime.min.js        # 核心运行时（含 _obsBus 统一观测总线与重构 _life）
│   └── panel.min.js          # 四页签控制台（首次打开按需懒加载）
├── theme/
│   └── modal-css.min.js      # 双形态面板样式
├── settings/
│   ├── releases.json         # 版本通道清单（JSON）
│   └── releases.min.js       # 版本元数据模块
└── versions/
    └── v3.8.1.min.js         # 自包含离线回退快照（已内联面板，零 404）
```

## `v3.8.2 LAB` 更新内容（Phase 1）

1. **`v3.8.1` 世界书折叠热修严谨重构（零 `:has()` / 防卡顿 / 防乱跳）**
   - 移除热修引入的 `:has()` CSS 规则，回归零 `:has()` O(1) `st-oce-wi-all-folded` 同步，兼容 `#WIEntryHeaderTitlesPC` 在列表内/外的全部布局，避免大世界书样式失效风暴。
   - 精准定位条目**外层**抽屉开关与图标，绝不误触嵌套在正文里的子抽屉；`wf_toggle_all` 不跳过 `.dormant`，折叠时自下而上按 8ms 帧预算分批执行、批处理期临时关闭 `jQuery.fx` 动画并实时钳位恢复滚动位置，彻底消除展开后乱跳与点击风暴。
   - 修复单条开关时 `inline-drawer-toggle`（原生 + jQuery）与微任务同帧更新顶部列标题及计数（移除 `e.all > e.total` 冗余死分支）。
2. **统一 DOM 观测总线（`_obsBus`）**
   - 合并 `document.documentElement`、`document.body`、`#left-nav-panel` 与 `#WorldInfo` 的重复 `MutationObserver`，微任务批处理分发；流式吐字期自动挂起非必要抽屉订阅。
   - TT 有界虚拟化（`Sn() === true`）下 `#chat` 保持 **0** 个观察器，且支持运行时动态切换即刻解绑。
3. **`_life` 生命周期重构**
   - 新增 `timeout()` / `interval()`（执行后自动出队，防止长会话闭包堆积）与 `scope()` 子作用域回收机制；`_obsBus.clearAll()` 纳入 `disposeAll()` 兜底清零。
4. **清零 5 项审计真 Bug**
   - 流式期 `Vn()` Short-circuit 改用 `IntersectionObserver` 集合 `Te`（O(1)、0 次 `getBoundingClientRect()` 回流）并补前置 `Sn()` 守卫；
   - 补齐 `freeze-flagged`、`_onSwipeTrim()` 与 `#chat` 新增楼层 `_deadImgSweep`/`jn()` 的 `Sn()` 有界虚拟化守卫；
   - 修复 `restore-latest` 失败吞错，补齐错误日志与 Toast 提示；
   - 统一 `MESSAGE_SWIPED`、`runDomRadar`、`ra()` 清道夫文案与 `offscreenAnimPause` 状态读值为实时 `Sn()`。
5. **修复 `v3.8.1` 离线回退快照 404**
   - `dist/versions/v3.8.1.min.js` 已内联 `v3.8.1` 对应 `panel.min.js`，从 `v3.8.2 LAB` 回退至 `v3.8.1` 100% 离线可用。

## 版权声明
Copyright © 2026 **KenTkymms**. All Rights Reserved. 详见 [LICENSE](./LICENSE)。
