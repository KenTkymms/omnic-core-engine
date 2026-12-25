# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v3.8.7 LAB`

> **实验室分支（`lab`）** · 同步 `main v3.8.4` + Phase 2 二级按需懒加载分包（**67 项**开关 · 桌面端默认冷启动 **0 额外模块请求**）
> 模块哈希：`panel=386ca51f` · `diag=666a57c2` · `ui-fold=c96564f2` · `hazard=f4cd8333`

## 分层目录 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与防黑屏切换加载器
├── releases.json             # 通道与回退快照清单
├── engine/
│   ├── runtime.min.js        # 核心运行时 (192.5 KB)
│   ├── panel.min.js          # 控制台渲染 + 描述 + 弹窗事件 (按需) · `386ca51f`
│   ├── diag.min.js           # 黑匣子 / 探针 / 存储与样式雷达 (按需) · `666a57c2`
│   ├── ui-fold.min.js        # 折叠三件套 / 搜索 / 扩展 UX 护盾 (按需) · `c96564f2`
│   └── hazard.min.js         # 极危舱 / 静态模糊 / 管线可选加速 (按需) · `f4cd8333`
├── theme/modal-css.min.js    # 双形态面板样式
├── settings/                 # 版本通道元数据
└── versions/v3.8.4.min.js    # 零乱码自包含离线回退快照（零 404）
```

## `v3.8.7 LAB` 更新内容

0. **`v3.8.7 LAB` P0 检修维护项（本版新增）**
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
   - 将 `diag` / `ui-fold` / `hazard` 拆为按需懒加载 ES 模块，面板描述与弹窗事件收口进 `panel.min.js`，冷启动核心 `runtime.min.js` 从 `468.8 KB` 降至 **`192.5 KB`**；
   - 全部按需分包统一带 SHA-8 缓存戳、版本握手与单次失配重试防死循环；桌面端默认冷启动 **0 额外模块请求**，`charSearchImeDebounce` / `customCssHeal` / `bgWakeLock` / `bgAudioKeepAlive` / `bgHiddenSlim` / `longSessionReload` 均为事件驱动按需触发。
3. **关键 Bug 修复与回归保障**
   - 修复 `_bindHostEvents()` 引用未定义 `wi_bound` 导致宿主事件注册中断的隐患；
   - 修复 `_obsBus._syncObs` 重建观察器签名时 `takeRecords()` 漏记录、`_schedFlush` 销毁态守卫、`_syncChatObs` 替换 `#chat` 残留旧监听；
   - 修复 `_seLab` 内 `$(e)` 误用与 `getStats`/`getStatus` 代理一致性、`ov_open` 跨包桥接、`Ca()` 版本失配防三次重试、CSS 模板插值压缩丢失后置空格；
   - 修复 `main v3.8.4` 上传中出现的乱码字符并清除世界书 CSS 重引入的 `:has()`。

Copyright © 2026 **KenTkymms**. All Rights Reserved.
