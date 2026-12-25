# 智械核芯 · 星仪重铸引擎 (实验室分支 `lab` · `v3.7.11 LAB`)

> 本分支为 **`lab` 实验室前沿测试分支**（当前 `v3.7.11 LAB`，四页签架构、共 **67 项**按需可逆开关，全部新增界面整理与实验能力默认关闭、按需开启），面向 **SillyTavern（ST）** 与 **TauriTavern（TT）** 桌面端及移动端，严格坚持**零侵入、不搬家原生 DOM、零 `fetch` 劫持、绝不另存明文密钥**的底层原则。

- **分支名**：`lab`（运行时通道 `n="experimental"`，面板哈希 `4b64f6c6`）
- **回退快照**：`stable` 离线回退槽位 `3.5.0`（全部 `file` 指针经校验存在）

## `v3.7.11 LAB` 更新重点

- **握手失配死循环与面板降级保护（N1）**：`runtime.min.js` 仅在 `PANEL_VERSION === e` 时复位重试标志，连续失配最多自动重试 1 次后展示可读错误壳；`panel.min.js` 为全部单例调用补齐可选链 `?.` 并新增 `catch` 降级壳与手动重试按钮。
- **工程底座与存储层收口（N2–N5）**：
  - `pf_detect_ext` 补齐第 4 层「原生预设控件被隐藏」实证避让（检 `#openai_max_tokens` / `#completion_prompt_manager`）；
  - `_cfgSnap.capture` 移至 `_ls.set` 成功后执行，`undo-cfg` / `_draftGuard` / `_readPos` 统一收口 `_ls`，移除死代码 `_ls.probeQuota`；
  - `_life` 新增 `dead` 守卫拒绝销毁后注册并移至 `destroy()` 最末尾兜底；
  - `_ddTurns` 过滤 `quiet` 生成；`ap_mark` 改为两阶段只读收集 → 批量写入；`ce()` 补转义单引号；`mt.applyLimit` 缺配置对象时干净退出。
- **性能与样式红线清障**：
  - 移除 `ENGINE_CSS` 中 `.mes_text *` 与 `:not(summary)` 全文档通配规则，`panic-cool` 改为激活时按需挂载独立 `<style id="omnic-panic-cool-style">`、退出即卸载；
  - 桌面端 `.st-oce-chat-scrolling` 穿透护盾改为仅当聊天区真实存在 `<iframe>` 时按需绑定，释放防抖调至 `220ms`（纯文本桌面聊天 0 滚动监听）；
  - `heightPrewarmer` 在支持原生 `overflow-anchor: auto` 的环境中跳过全部同步布局读取（0ms JS FSL）。
- **TauriTavern Canary `2026.12.25` 专项适配**：
  - 豁免 `#Backgrounds` / `#bg_menu_content` 图片源卸载，杜绝 `/bg` 与背景缩略图空白；
  - 检测到宿主新宏引擎（`experimental_macro_engine` 或 `MacroEngine.canSkipEvaluation`）时自动让权宏快通拦截；
  - 为 `content-visibility: auto/hidden` 规则补齐 `@supports` 守卫，防止老版本 iOS WebKit 条目塌缩。
- **世界书折叠体验重构（`worldInfoFold`）**：
  - 将「全折 / 全展」合并为单枚智能按钮 **「一键展开 ▾ / 一键折叠 ▴」**（分批处理中支持再次点击取消，并与原生 `#OpenAllWIEntries` / `#CloseAllWIEntries` 状态联动）；
  - 折叠态纯 CSS 极简隐藏条目头部低频参数（位置/深度/顺序/概率及全部折叠时的对应 PC 表头），展开态完整显示所有参数；`wf_is_open` 去除 `offsetHeight` 读取，`wf_sync_cv` 升级为两阶段读写分离。

## 当前界面整理能力

- **API 界面极简折叠（`apiUiEnhance`）**：纯 CSS 折叠 API 抽屉多余区块与端点预览提示，保留端点 URL、密钥、模型选择与连接测试按钮，自动避让外部接管插件。
- **世界书极简折叠（`worldInfoFold`）**：折叠顶部全局设置区，单键「一键展开/折叠」，折叠态隐藏低频参数、展开态显示全部参数，自动避让外部改造插件。
- **预设界面折叠（`presetUiFold`）**：三段跨块区间算法兼容 TT 四块式 `#ai_response_configuration`，零回流折叠采样/高级参数与 Logit 偏置区。

## 黑匣子诊断日志（按需开启）

- `diagLogEnabled` **默认关闭**（零后台慢帧监听、零落盘开销；老版本升级时会经 `_v320StableDiagOff` 一次性关闭旧常驻开关）。
- 排查卡顿或核对避让状态时，在控制台 **「⌬ 遥测 → 黑匣子诊断日志」** 手动开启并导出已脱敏 JSON 报告。
