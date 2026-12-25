# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v4.0.0`

面向 **SillyTavern（ST）** 与 **TauriTavern（TT）** 桌面端及移动端的**零侵入高性能流畅引擎**——采用五包按需懒加载架构（核心 `runtime.min.js` 仅 **`193.4 KB`**，桌面端与手机端默认冷启动 **0 额外模块请求**），内置双形态星仪控制台、**64 项**可逆开关、零 `setInterval` 劫持、全生态智能让权与自包含离线回退。

> 模块哈希：`panel=4214fec8` · `ui-fold=460b42d7` · `hazard=2f290001` · `diag=54d6aa11`

## 一键安装（原生扩展）

1. 在酒馆中打开 **扩展（Extensions）→ 安装扩展（Install Extension）**。
2. 粘贴以下 Git 仓库地址并点击安装：

```text
https://github.com/KenTkymms/omnic-core-engine
```

3. 安装完成后刷新或重启一次即可自动启用；支持一键更新与零残留卸载。

- **正式版分支（`main` · 当前 `v4.0.0`）**：默认关闭后台诊断黑匣子，日常聊天零监控开销；仓库已瘦身（清理 8 个冗余/损坏历史快照，仅保留干净自包含 `v3.8.4` 回退快照）。

## 分层目录 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与防黑屏离线切换加载器
├── releases.json             # 通道与回退快照清单
├── engine/
│   ├── runtime.min.js        # 核心运行时 (193.4 KB)
│   ├── panel.min.js          # 四页签控制台 + 描述 + 弹窗事件 (按需) · `4214fec8`
│   ├── ui-fold.min.js        # 折叠三件套 / 搜索 / 全局拖拽保护 / 扩展 UX 护盾 (按需) · `460b42d7`
│   ├── hazard.min.js         # 极危舱 / 静态模糊 / 精准脱壳 / 管线可选加速 (按需) · `2f290001`
│   └── diag.min.js           # 按需遥测 / 探针 / 存储与样式雷达 (按需) · `54d6aa11`
├── theme/modal-css.min.js    # 双形态面板样式（首开注入后常驻）
├── settings/                 # 版本通道元数据
└── versions/v3.8.4.min.js    # 零乱码自包含离线回退快照（零 404）
```

## `v4.0.0` 正式版里程碑

1. **五包按需懒加载 + 全分包 0 裸 `MutationObserver`**：
   - 将 `panel` / `ui-fold` / `hazard` / `diag` 全部拆为带 SHA-8 缓存戳与版本握手的按需 ES 模块，核心 `runtime.min.js` 从 `468.9 KB` 降至 **`193.4 KB`**（缩减 **58.8%**）。
   - 全量局部观察器统一收口至共享 `_obsBus`（四大懒加载分包 **0 裸 MO**，流式期统一降频）。
2. **深度流畅度与交互升级**：
   - **流式帧预算减负**：统一收敛至 `html.st-oce-streaming`，压制尾楼多余阴影/滤镜与非必要子动画（保留 `.fa-spin` / `.fa-pulse`），且绝不向 `.mes` 施加 `contain: layout`。
   - **输入优先切片**：`_isInputPending()` + `_yieldSlice()`（`scheduler.yield()` → `MessageChannel` → `setTimeout(0)`），滑动与点击即刻让路。
   - **巨型图片/Base64 降载**：非尾楼内容图自动标记 `fetchPriority="low"`，超过 64 KB 的 `data:image/` Base64 纳入离屏无损释放与切卡清理。
   - **按楼层精准脱壳（`panic-hist`）**：仅按直接 `.mes` 维护 `data-oce-tail="1"`（保留尾 2 楼完整交互，免疫非 `.mes` 节点错位），点击历史旧楼可单楼临时唤醒。
   - **全局 sortable 仅三条杠拖拽保护**：覆盖世界书、预设列表与全部 `handle: false` 列表，禁用/卸载时 100% 还原原选项与 `draggable` 状态。
3. **TauriTavern Canary `2026.12.25` 深度对齐**：
   - 保护 `[data-tt-runtime-slot-id]` 内 JS-Slash-Runner 与 LittleWhiteBox（`.xiaobaix-iframe-wrapper`）托管 iframe / canvas / details，校验 `embedded_runtime_profile !== "off"`。
   - `blockAutoFocus` 放行应用内助手（`#tt-assistant` / `.ttia-root`）与 TT 设置窗；`backGuard G()` 纳入 `#tt-assistant`。
   - 世界书折叠跳过 TT 原生离屏 `.world_entry.dormant` 条目的备注锁修改与锚点布局读取；解除 `drawerImgUnload` 对 `panel_runtime_profile` 的误让权。
   - TT 端自动隐藏并硬锁冲突/重叠开关（`macroAndSaveFastPath` / `hiddenPanelCoalesce` / `bgWakeLock` / `bgAudioKeepAlive` 及有界虚拟化下 `chatIdlePrune` / `ttTailLock`），标准 ST 网页端完整保留。
4. **崩溃清零与负面优化移出（67 → 64 项）**：
   - 修复切回前台必现 `TypeError: _netGuard.onVisible is not a function`；补齐 `En` 等全部懒代理兜底方法（`sync` / `clearAllLogs` / `exportToFile` / `buildExportReport` / `auditCss`）。
   - 修复 `hazard.min.js` `_diAct` 异步回调裸 `ln` 崩溃、`_lazyLoad` 销毁后僵尸模块复活隐患，以及原型链叠加包装后的卸载崩溃。
   - 移除 3 项负面优化（`hzClampIntervals` / `fastTextShaping` / `riskSystemFont`），彻底取消 `window.setInterval` 劫持。
   - 全面清零 `U+FFFD` 乱码与 CSS `:has()`。
5. **仓库瘦身**：清理 `main/dist/versions/` 中 8 个冗余/损坏历史快照，仓库体积从 `3.52 MB` 降至约 `1.00 MB`（缩减 **71%+**）。

Copyright © 2026 **KenTkymms**. All Rights Reserved.
