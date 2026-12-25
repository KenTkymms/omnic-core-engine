# 智械核芯 · 星仪重铸引擎 (实验室分支 `lab` · `v3.7.13 LAB`)

> 本分支为 **`lab` 实验室前沿测试分支**（当前 `v3.7.13 LAB`，四页签架构、共 **67 项**按需可逆开关，全部新增界面整理与实验能力默认关闭、按需开启），面向 **SillyTavern（ST）** 与 **TauriTavern（TT）** 桌面端及移动端，严格坚持**零侵入、不搬家原生 DOM、零 `fetch` 劫持、绝不另存明文密钥**的底层原则。

- **分支名**：`lab`（运行时通道 `n="experimental"`，面板哈希 `e276b882`）
- **回退快照**：`stable` 离线回退槽位 `3.5.0`（全部 `file` 指针经校验存在）

## `v3.7.13 LAB` 更新重点

- **P0 回归、性能风暴与核心失效清零**：
  - **TT 返回键防误触退聊恢复**：保留 TT 宿主优先消费弹窗/抽屉，并在调用宿主 `handleBackNavigation()` 同步期精确拦截无弹窗时的合成 `#option_close_chat` 点击，首次弹 2s 确认提示并返回 `true`，二次滑动放行退聊；
  - **离屏视频卸载与离屏动效冻帧修复**：`_refreshChatCache()` / `oo()` 补齐对 `deepUnloadVideos` / `offscreenAnimPause` / `_vidSet` / `_oaSet` 的追踪，防止回滚后动画永久冻死或视频永不卸载；移除 `wa` 中对应 3 项媒体卸载开关，开启即刻执行；
  - **全局点击风暴收敛**：世界书/预设/API 折叠的捕获期点击监听仅在命中对应抽屉入口/内部时触发，普通聊天区点击零开销，并移除 `ap_live_on` 重复观察器；
  - **`ch_run()` 与 `_seLab` 修复**：`ch_run()` 优先读取 `powerUserSettings.custom_css`；`_seLab` 新增 `pruneDetails()` 与 `qEl` 追踪，切房释放旧聊天冰封节点引用并在新聊天正常重绑。
- **P1 面板、黑匣子与宿主协同加固**：
  - 修复 `riskFreezeDetails` 标题运算符优先级显示 `([object Object]块)` 及 `upd-apply` 进入更新态后按钮消失的问题，并给 `?? 0 > 0` 表达式补齐显式括号；
  - 修复 `panel.min.js` 内全部未定义 CSS 变量（`--om-line` / `--om-bg2` / `--om-fg` / `--om-danger`）与类（`.omnic-box-title` / `.omnic-trow-main` / `.omnic-trow-desc` / `.is-on`）及 `_panelShell()` 降级外壳类；
  - 黑匣子 `En` 清空后不再于 `sync(false)` / `pagehide` / `uninstall` 写回 `localStorage`，并重置峰值指标；
  - `im_clk` 修复过期双击态吞单击，并在外部沉浸模式激活时硬阻断切换开启；`Ea()` / `pm_apply()` 追踪 DOM 替换并重绑观察器，`wi_sync()` 补 `childList: true`，`_bindHostEvents()` 为世界书补晚绑定；补齐剩余 6 处 `Sn()` 有界守卫。
- **P2 边界与细节修复**：
  - `core.min.js` `switchVersion()` 增加并发锁防止连点竞态；
  - 修正 `_deadImgErr` / `_deadImgSweep` 图片卸载标记错写、`_readPos.f()` 数字清洗与 `E()` 跳转及安全区/日间主题配色、`te_clk` 走 `E()`、OLED 全链路补检 `body`、更新 `_od` 文案并将 `_vidSet.size` 计入遥测视频计数。

## `v3.7.12 LAB` 更新重点

- **P0 崩溃与功能失效清零**：
  - 修复 `riskFreezeDetails`（`_seLab.W`）内 `let e=0` 遮蔽 `document` 导致 100% 抛 `TypeError` 的致命崩溃，并补 `try/catch` 与 `Sn()` 有界虚拟化守卫；
  - 修复 `readPosMemory` 在 TT 原生有界虚拟化与纯文本聊天中未挂载 `scroll` 监听（0% 触发）及部分窗口误删断点的 Bug，纯读断点模式下跳过无意义的 1180ms 休眠计时器。
- **TauriTavern 有界虚拟化与宿主契约加固**：
  - 为 `_reclaimMesCanvas` / `foldLongCode` / `foldLongTables` / `collapseHistoryDetails` / `_hzStyles` / `dedupeFloorStyles` / `riskFreezeDetails` 全部 7 项楼层 DOM 修改模块补齐 `Sn()` 守卫，且在 `Re` 中补 `_tfold.schedule` 覆盖加载更多历史楼；
  - `__TAURITAVERN_HANDLE_BACK__` 改为**宿主优先消费**（先调宿主原处理器，返回 `true` 即放行，避免误拦 TT 新浮层）并新增 ABI 版本合法性校验；
  - `core.min.js` 兼容 `HEAD` 返回 `405/501`，仅在 `404/410` 标记缺失，并修复恢复条切版本吞错；`ENGINE_CSS` 全量 `content-visibility: auto` 补齐 `@supports` 守卫护航老版本 iOS WebKit。
- **世界书折叠（`worldInfoFold`）深度加固**：
  - 改用纯 CSS 兄弟选择器 `.inline-drawer-icon:not(.up):not(.fa-circle-chevron-up):not(.fa-chevron-up) ~ .flex-container .WIEnteryHeaderControls` 隐藏低频参数，彻底消除解冻/异步展开偶发死藏；
  - 修复 `wf_clk_cb` 双定时器自杀、绑定 `inline-drawer-toggle`、追踪 `wf_obs_list_el` 重挂载，并将 TT `.dormant` 计入总数（显示 `开/可见·共总数`）。
- **生命周期、黑匣子与边界安全**：
  - 6 项全局清理移出 `if (CHAT_CHANGED)` 保障无条件卸载，`eventSource` 补齐延迟重试（最多 10 次 × 500ms），`sa()` 补清理全局 `Xe`；
  - 黑匣子 `En.B` 去除暴力 `.slice(0, 52000)`，改为渐进式合法 JSON 裁剪，并补全 macOS `/Users/` 与 Linux `/home/` 路径脱敏；
  - `_seLab.D` 豁免核心与常用插件样式表，`hard` 模式保护配色/变量/光标等交互属性；`_hzTimer` 与 `consoleStormGuard` 增加原型链身份校验与分通道独立限流；
  - `_cfgSnap` 收口 `_ls`，`undo-cfg` / `reset-cfg` / `Ba()` / 导入补全主题、悬浮球坐标、休眠与卸载还原；`di_sync` 避让柏宝箱头像懒加载，`_cbFb` 适配弹窗焦点陷阱，`_stallWatch` 计入 `.mes_reasoning` 并修正尾楼判定。
- **一致性与视觉细节**：
  - `st-oce-tt-strip-shadow` 不再剥离 `.avatar img` / `.mes_button` 的 `filter`（保留主题反色图标）；
  - 统一核心基座文案与计数（15/15），准确显示「部分让权」；桌面端禁用项（含 `typingGuard` / `scrollDismissKeyboard`）显示关闭态且不挂多余监听。

## 当前界面整理能力

- **API 界面极简折叠（`apiUiEnhance`）**：纯 CSS 折叠 API 抽屉多余区块与端点预览提示，保留端点 URL、密钥、模型选择与连接测试按钮，自动避让外部接管插件。
- **世界书极简折叠（`worldInfoFold`）**：折叠顶部全局设置区，单键「一键展开/折叠」，折叠态隐藏低频参数、展开态显示全部参数，自动避让外部改造插件。
- **预设界面折叠（`presetUiFold`）**：三段跨块区间算法兼容 TT 四块式 `#ai_response_configuration`，零回流折叠采样/高级参数与 Logit 偏置区。

## 黑匣子诊断日志（按需开启）

- `diagLogEnabled` **默认关闭**（零后台慢帧监听、零落盘开销；老版本升级时会经 `_v320StableDiagOff` 一次性关闭旧常驻开关）。
- 排查卡顿或核对避让状态时，在控制台 **「⌬ 遥测 → 黑匣子诊断日志」** 手动开启并导出已脱敏 JSON 报告。
