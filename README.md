# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v3.8.10 LAB`

> **实验室分支（`lab`）** · 同步 `main v3.8.4` + Phase 2 二级按需懒加载分包（**64 项**开关 · 桌面端与手机端默认冷启动 **0 额外模块请求**）
> 模块哈希：`panel=49c1a171` · `diag=895e028a` · `ui-fold=2d8e9c09` · `hazard=e98203ee`

## 分层目录 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与防黑屏切换加载器
├── releases.json             # 通道与回退快照清单
├── engine/
│   ├── runtime.min.js        # 核心运行时 (193.3 KB)
│   ├── panel.min.js          # 控制台渲染 + 描述 + 弹窗事件 (按需) · `49c1a171`
│   ├── diag.min.js           # 黑匣子 / 探针 / 存储与样式雷达 (按需) · `895e028a`
│   ├── ui-fold.min.js        # 折叠三件套 / 搜索 / 扩展 UX 护盾 (按需) · `2d8e9c09`
│   └── hazard.min.js         # 极危舱 / 静态模糊 / 管线可选加速 (按需) · `e98203ee`
├── theme/modal-css.min.js    # 双形态面板样式
├── settings/                 # 版本通道元数据
└── versions/v3.8.4.min.js    # 零乱码自包含离线回退快照（零 404）
```

## `v3.8.10 LAB` 更新内容

0. **`v3.8.10 LAB` TT Canary `2026.12.25`（`dev@4f1bab5966e4`）对齐修补（本版新增）**
   - **修复 `hazard.min.js` `_diAct` 异步崩溃与误让权**：修复点击抽屉图标 120ms 后裸 `ln` 引发的 `ReferenceError`，并依据 TT `1a916348`（`panel-runtime` 从不托管 `#right-nav-panel`、也不再托管 `#Backgrounds`）解除 `drawerImgUnload` 对 `panel_runtime_profile` 的误让权。
   - **TT Embedded Runtime 与 LWB 护盾补齐**：针对 `managed-iframe-slot.js` 在微任务里移除 `data-tt-runtime-managed` 的特性，补充 `[data-tt-runtime-slot-id] iframe` 休眠可见性护盾、`v()` / `<canvas>` 对 `.xiaobaix-iframe-wrapper` 的识别、`riskFreezeDetails` 对 `[data-tt-runtime-slot-id]` 的跳过，以及 `hasTtEmbeddedRuntime` 对 `embedded_runtime_profile !== "off"` 的判定。
   - **应用内助手与设置弹窗兼容**：`blockAutoFocus` 放行 `#tt-assistant` / `.ttia-root` / `#tt-settings-root` / `.tt-settings-modal` 程序化聚焦；`backGuard G()` 纳入 `#tt-assistant`。
   - **世界书 `.dormant` 离屏减负**：对齐 TT `c4aeeccf`，`wf_sync_cv` 与 `wf_toggle_all` 跳过离屏 `.world_entry.dormant`，避免不必要的备注锁修改与 `offsetTop`/`offsetHeight` 强回流。
   - **文档修正**：README 开关计数修正为 **64 项**。

0.0. **`v3.8.9 LAB` 终极提纯检修项（沿用）**
   - **防僵尸懒加载**：`_lazyLoad` 在 `import()` 入口与返回后双重校验 `__isDead()`，销毁期彻底杜绝在途模块复活与样式回插。
   - **TT 隐藏硬锁（零删除，ST 完整保留）**：`macroAndSaveFastPath` / `hiddenPanelCoalesce` / `bgWakeLock` / `bgAudioKeepAlive` 在 TT 端隐藏并硬锁；`chatIdlePrune` / `ttTailLock` 在 TT 原生虚拟化启用时自动隐藏并硬锁；`Da()` 计数自动剔除隐藏项；标准 ST 网页端全部可用。
   - **移出 3 项负面优化（67 → 64 项）**：移除 `hzClampIntervals`（不再劫持全局 `setInterval`）、`fastTextShaping`、`riskSystemFont` 及其 CSS/UI 入口，旧配置自动迁移清零。
   - **全懒加载分包 0 裸 MO**：`ui-fold`（4 个）与 `hazard`（2 个）局部 `MutationObserver` 全部统一收口进 `_obsBus`（流式期统一降频）。

0.1. **`v3.8.8 LAB` P1 加固检修项（沿用）**
   - **原型链崩溃修复与零 `getItem` 缓存**：`_lsGuard`、`_hzTimer`、`blockAutoFocus` 改用闭包不可变原始引用（第三方叠加包装后卸载永不崩溃）；`_lsGuard` 改为纯内存 `Map` 去重缓存（上限 128 键），彻底消除同步 `getItem` 反开销；`blockAutoFocus` 自动放行弹窗/对话框输入框。
   - **TT 冲突开关硬锁定**：在 `K.isTT` 下硬锁 `macroAndSaveFastPath`、`hiddenPanelCoalesce`、`bgWakeLock`、`bgAudioKeepAlive`（配置加载层、逻辑层、面板 UI 与点击拦截四重防护）。
   - **收紧 `st-mate` TT 让权判据**：不再仅凭裸 `stm-shell-active` / `stm-turbo-active` 或纯设置字段让权，要求存在真实顶栏/休眠节点/锚点 DOM，根治双空转。
   - **OOM 门限与流式细节打磨**：`B()` 堆占比阈值由 `0.25` 抬至 `0.35`（移动 640/896、桌面 768/1400）；流式尾楼动画暂停放行 `.fa-spin` / `.fa-pulse`。
   - **观察器与解绑加固**：`Pe` / `Oe` 收口进 `_obsBus`（`runtime.min.js` 裸 MO 降至 2 个），`ui-fold` 保存 `eventSource` 引用确保销毁期稳定解绑。

0.2. **`v3.8.7 LAB` P0 检修维护项（沿用）**
   - **全局 sortable `.drag-handle` 保护**：将世界书专属保护升级为全局 `sg_*` 管理器，覆盖世界书、预设列表及 6 个 `handle: false` 列表（`kobold_order`、`koboldcpp_order`、`llamacpp_samplers_sortable`、`sampler_priority_container`、`sampler_priority_container_aphrodite`、`qr--global-setList` 等）；对无原生把手列表自动注入轻量 `☰` 把手并临时关闭 `draggable="true"`，禁用/卸载时 100% 还原原选项、移除注入节点并恢复 `draggable`。
   - **手机端冷启动 0 加载 `hazard.min.js`**：从 `mobile` 默认档移出 `dedupeFloorStyles`、`consoleStormGuard`、`bgHiddenSlim`、`longSessionReload`（附带 `_v387MobileColdBootMigrated` 一次性迁移，保留用户此后手动开启权利）。
   - **`panic-hist` 精确尾 2 楼与点击优先级**：改为仅按直接 `.mes` 节点实时维护 `data-oce-tail="1"`（彻底免疫书架/欢迎面板等非 `.mes` 节点错位）；捕获期唤醒旧楼时标记 `__oceFloorWoken` / `_pcWakeTs`，让 `immersiveReadMode` 与 `tripleTapEdit` 自动让出首击。
   - **统一流式 CSS 信号与 `data-tt-chat-end` 边界**：将 `st-oce-tt-stream-focus` 全部收敛至 `html.st-oce-streaming`（同步 `data-generating`、`#mes_stop` 与生成事件）；将 `data-tt-chat-end` 豁免限制在真实尾部 4 楼，防止旧楼残留标记阻塞休眠与高度预热。

0.5. **Phase 3 深度减负与全量审计修复（沿用 v3.8.6）**
   - **跨包引用清零**：修复 `ui-fold.min.js` 遗漏 `$(M)`、`v`、`E` 与 `panel.min.js` 遗漏 `le`、`kn` 导致的潜伏 `ReferenceError`，并将 `Me` 图片缓存改为 `let` 在 `CHAT_CHANGED` 与销毁时释放；
   - **流式输出期深度减负**：`data-generating="true"` 期间压制尾楼 `.mes_text` 阴影/滤镜与子动画（绝不向 `.mes` 施加 `contain: layout`），并让 `_seLab` 样式去重在吐字期自动退让；
   - **输入优先切片**：新增 `_isInputPending()` 与 `_yieldSlice()`（`scheduler.yield()` → `MessageChannel` → `setTimeout(0)`），接入 `Tn` 高度预热与 `_seLab` 批量任务，滑动/点击即刻让路；
   - **巨型图片解码降载**：非尾楼内容图自动标记 `fetchPriority="low"`，并将大于 64 KB 的 `data:image/` Base64 图纳入离屏无损释放与切卡清理；
   - **按楼层精准脱壳**：在原“核弹卡脱壳”卡片内新增 **历史旧楼精准脱壳（保留尾 2 楼）** 模式，点击旧楼可单楼临时唤醒（`data-oce-floor-wake`），零新增开关、纯 CSS 无 `:has()`。

1. **完整同步 `v3.8.4` 世界书 5 项升级（零乱码 / 零 `:has()`）**
   - 活节点引用 `wf_bar_el` + `wf_dedupe_bars()` 根治工具条重复增殖，条目列表晚挂载时自动归位至正上方；
   - 锁定世界书条目与表单容器宽度，消除展开态与折叠态卡片宽度不一致；
   - 极速同步一键展开/折叠（无 8ms 分片中断与“处理中…”卡死），并升级为**单次锚点相对滚动锁定**；
   - 条目备注框 `textarea[name="comment"]` 默认只读防误触，双击/双触解锁编辑，失焦自动复锁，禁用时全量解锁；
   - 仅允许按住三条杠（`.drag-handle`）拖拽排序，滑屏不误拖，且禁用时自动恢复原有 jQuery sortable 选项。
2. **二级按需懒加载分包（Phase 2）**
   - 将 `diag` / `ui-fold` / `hazard` 拆为按需懒加载 ES 模块，面板描述与弹窗事件收口进 `panel.min.js`，冷启动核心 `runtime.min.js` 从 `468.9 KB` 降至 **`193.3 KB`**；
   - 全部按需分包统一带 SHA-8 缓存戳、版本握手与单次失配重试防死循环；桌面端默认冷启动 **0 额外模块请求**，`charSearchImeDebounce` / `customCssHeal` / `bgWakeLock` / `bgAudioKeepAlive` / `bgHiddenSlim` / `longSessionReload` 均为事件驱动按需触发。
3. **关键 Bug 修复与回归保障**
   - 修复 `_bindHostEvents()` 引用未定义 `wi_bound` 导致宿主事件注册中断的隐患；
   - 修复 `_obsBus._syncObs` 重建观察器签名时 `takeRecords()` 漏记录、`_schedFlush` 销毁态守卫、`_syncChatObs` 替换 `#chat` 残留旧监听；
   - 修复 `_seLab` 内 `$(e)` 误用与 `getStats`/`getStatus` 代理一致性、`ov_open` 跨包桥接、`Ca()` 版本失配防三次重试、CSS 模板插值压缩丢失后置空格；
   - 修复 `main v3.8.4` 上传中出现的乱码字符并清除世界书 CSS 重引入的 `:has()`。

Copyright © 2026 **KenTkymms**. All Rights Reserved.
