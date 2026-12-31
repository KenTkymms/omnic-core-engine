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
| `uifold` | `dist/engine/ui-fold.min.js` | `16a82c61` |
| `hazard` | `dist/engine/hazard.min.js` | `64cffac2` |
| `eg` | `dist/engine/event-gate.min.js` | `0e4a6286` |
| `panel` | `dist/engine/panel.min.js` | `38f37e32` |

## 本版重点（v6.6.6 实验版）

- **标准语法压缩构建版（零混淆）**：使用 `esbuild` AST 级压缩与去注释。
- **离屏前端卡预算保活（`iframe-budget.min.js`）**：预算内原地保活（手机 7 / 桌面 16 槽），超预算按优先级脱水并留等高占位（满槽显示「点击恢复前端卡」），`blob:` 异步预缓存源码，单槽冷恢复不派发 `MESSAGE_UPDATED`；遇 TT 原生虚拟化 / ER / 超频 / 轻舟 / 砚台(`st-mate`) 休眠 100% 退让，并排除 `.stm-*` 小游戏浮窗 iframe。
- **Canary 12.26 贴底窗口护盾**：进房（`CHAT_CHANGED`）与删楼（`MESSAGE_DELETED`）后 1.2s 内跳过历史图片 DOM 改写与深卸载。
- **实测高度缓存 & 方向非对称预热**：实测 `offsetHeight` 按 `mesid` 缓存回填占位（400 上限，宽度变化 >20px 失效）；滚动方向 80px 滞回动态分配上下预热窗口。

## 历史回退快照

- **`v5.2.0`**（2026-12-30 · 正式版）：`dist/versions/v5.2.0.min.js`
- **`v5.1.0`**（2026-12-29 · 正式版）：`dist/versions/v5.1.0.min.js`

## 更新日志

- **`v6.6.6`** (2027-01-01)：v6.6.6 实验版（lab 分支 · 标准语法压缩构建版（零混淆） · 0入侵底座升级与审计收口）：①核心基座升级（0入侵，TT 虚拟化/外部优化自动让权）：施密特双层迟滞（休眠唤醒与入睡保留 2 楼迟滞带，滚动方向变更同步刷新签名，消除临界区反复抖动）、后台标签页 250ms 降频与尾回调排期、固定 4ms 稳定切片预算（无任务零空转 rAF）、实测高度按 mesid 缓存回填占位（关闭预热或楼层失效时一并清理）；②清理潜在侵入与多余开销：移除灯箱 blob: URL 吊销与第三方插件选择器监听、移除隐藏 API 表单无效 CSS、移除与浏览器原生 overflow-anchor 叠加的反向滚动补偿；③体验区打磨与补全：inputDraftGuard 新增流式断线半截回复防丢抢救（流式仅驻留内存，4s 节流/切后台/断流写单键，过滤 quiet 后台静默生成，昼夜主题适配与安全区避让，检测 VeridisTavern 实时运行态精准退让并在面板标注状态）；presetEntryGroups 分组菜单新增整组开关并记忆组内原有启用态（按帧分片点选防卡顿）；超宽代码块自动换行按钮读写分离并补齐卸载清理；genDoneReplyTop 仅在刚结束生成 4s 内响应切 swipe，不打断手动翻卡；④lab 专属 🔒 悬浮球口令解锁（SHA-256 校验，16px 防 iOS 放大、去毛玻璃并适配昼夜主题、放行 ?omnic_ver= 紧急回滚、按 6.6 系列记忆解锁、卸载清理定时器与未决 Promise），保留 v5.2.0 + v5.1.0 正式版离线回退快照。
