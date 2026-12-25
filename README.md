# 智械核芯 · 星仪重铸引擎 (实验室分支 `lab` · `v3.7.10 LAB`)

> 本分支为 **`lab` 实验室前沿测试分支**（当前 `v3.7.10 LAB`，四页签架构、共 **67 项**按需可逆开关，全部新增界面整理与实验能力默认关闭、按需开启），面向 **SillyTavern（ST）** 与 **TauriTavern（TT）** 桌面端及移动端，严格坚持**零侵入、不搬家原生 DOM、零 `fetch` 劫持、绝不另存明文密钥**的底层原则。

- **分支名**：`lab`（运行时通道 `n="experimental"`，面板哈希 `79ca7a64`）
- **回退快照**：`stable` 离线回退槽位 `3.5.0`（全部 `file` 指针经发版管线存在性校验）

## `v3.7.10 LAB` 更新重点

- 构建管线单源自动化：同一脚本统一注入版本号、通道常量（experimental/stable）、manifest 与构建期 panel.min.js SHA-256 短哈希，校验所有 releases.json 离线回退指针存在性，并自动同步 README 的页签数、开关数与回退槽位。
- panel / runtime 契约握手：panel.min.js 导出 PANEL_VERSION，加载期与渲染期双端校验运行时版本，一旦因缓存失配自动带时间戳 &r= 强制重载一次，消除白屏/半旧面板隐患。
- 存储层收口与 _hb 刷新：新增统一守卫封装 _ls（配额探测、JSON schema 校验、写满/写失败 30 秒节流轻提示），收口核心配置保存与宿主备份；_hb 新增 30 秒 TTL 与跨标签页 storage 事件自动失效。
- 中央生命周期注册表 _life：统一托管事件监听、观察器与定时器，destroy() 末尾调用 _life.disposeAll() 兜底清零，防止未来新模块遗漏解绑；配套自动化冒烟回归测试每版必跑。

## 累计核心实验能力（`v3.7.1 – v3.7.4 LAB`）

- **API 连接界面整理（`apiUiEnhance`）**：顶栏只读状态与原生 `connectionManager` 配置档快捷切换、低频区零回流纯 CSS 折叠、100% 零侵入只读候选模型快筛（绝不改写原生 `<option>`），精准避让 `api-manager`、`ST-ApiLink`、`st-mate` API 接管与外部框架。
- **世界书折叠与整理（`worldInfoFold`）**：无搬家折叠顶部设置、白名单护航收纳条目低频高级参数、显式「⇅ 排序态」轻量防漂移拖拽与分批全折/全展，按子能力精准让权鸡尾酒并兼容 TT `panel="aggressive"`。
- **预设界面折叠（`presetUiFold`）**：三段跨块树区间算法原生兼容 TT 四块式 `#ai_response_configuration`，零回流纯 CSS 折叠采样/开关/Logit 偏置区。

## 黑匣子诊断日志（按需开启）

- `diagLogEnabled` **默认关闭**（零后台慢帧监听、零落盘开销；老版本升级时会经 `_v320StableDiagOff` 一次性关闭旧常驻开关）。
- 排查卡顿或核对避让状态时，在控制台 **「⌬ 遥测 → 黑匣子诊断日志」** 手动开启并导出已脱敏 JSON 报告。
