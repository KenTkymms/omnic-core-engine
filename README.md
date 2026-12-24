# 智械核芯 · 星仪重铸引擎 (实验室分支 `lab`)

> 本分支为 **`lab` 实验室前沿测试分支**（当前 `v3.5.3 LAB`，共 **58 项**按需可逆开关，稳定版 `main` 当前为 `v3.5.0`），基于零回流引擎构建并率先验证各项新特性与 TauriTavern / SillyTavern 双端适配，同时保留 `lab` 专属「黑匣子诊断日志」。

## 安装方式（酒馆原生扩展）

在酒馆「扩展 → 安装扩展」中填写：

- **仓库地址**：`https://github.com/KenTkymms/omnic-core-engine`
- **分支名**：`lab`

## `v3.5.3 LAB` 更新重点

### 1. 渲染与文本排版增强
- **HarfBuzz 极速字形整形增强（`fastTextShaping`）**：在正文块级标签（`p / li / blockquote / h1-h4`）上追加 `text-wrap: wrap !important`，消除现代主题 `pretty` / `balance` 断行回溯重排，严格避开 `<pre>`、`<code>` 与表格单元格。

### 2. 计算与内存舱（+3 项，默认关闭按需开启）
- **离屏视频硬件解码器真释放（`deepUnloadVideos`）**：超出深卸载距离的离屏 `<video>`（含多 `<source>`）释放解码器并锁定 `minHeight` 防跳动，回滚视口自动恢复进度与播放态；跳过 `blob:`/`data:`，联动星轨深卸载滑块，TT 原生虚拟化开启时自动让权。
- **切后台防杀进程瘦身（`bgHiddenSlim`）**：切后台且未在生成时按 8 秒冷却回收关闭态抽屉大图并触发视口瘦身；TT 双托管（原生虚拟化 + 面板运行时）下自动让权。
- **历史超长 Markdown 表格收容（`foldLongTables`）**：纯 CSS 零回流折叠历史楼层 `≥ 12` 行的无类名纯 Markdown 表格（留前 8 行 + 展开按钮），跳过首楼、最近楼层、TT 哨兵 `[data-tt-chat-end]` 及前端状态栏卡片。

### 3. 输入法护盾与阅读体验（+3 项，默认关闭按需开启）
- **输入框草稿防丢暂存（`inputDraftGuard`）**：800ms 防抖按聊天 ID 暂存草稿（LRU 5 房 / 单条 8KB），切房/切后台/`pagehide` 即时落盘，冷启或切回自动恢复，发后双事件同步清空。
- **滑屏看文自动收起软键盘（`scrollDismissKeyboard`）**：仅移动端生效，全程 `{ passive: true }` + 单手势锁 + 纵向滑动主导阈值，不误伤横滑与楼内编辑框。
- **长聊天断点续读胶囊（`readPosMemory`）**：二分查找视口顶部楼层，滚回底部 1 屏内自动清零；偏离位置重进时在顶部（`top: 68px`，避让 TT 底部抽屉栏）弹出 6 秒胶囊，点击自动取消进房滚屏并跳回唤醒离屏节点。

### 4. 防误触、续航与交互修复
- **防误触连点重发（`guardDoubleSend`）**：捕获级仅拦截 `1.5s` 内相同非空正文的真实点击连发，放行脚本程序化发送。
- **流式断流 45 秒超时提醒（`genStallAlert`）**：零 `MutationObserver`，5 秒极轻轮询且需正文真实增长 `≥ 2` 次后才启动 45 秒计时，免疫推理首字等待与非流式误报。
- **体验热修复**：修复拖动悬浮球松手时因 `transition` 提前恢复导致的横移回弹抖动；修复第三方弹窗带关闭动画时 `st-oce-overlay-active` 偶发残留。

### 5. `v3.5.1 – v3.5.2 LAB` 累计实验能力
- **插件协同与兼容舱**：输入法组字热键护盾（`imeHotkeyGuard`）、WebView / 局域网剪贴板兜底（`clipboardFallback`）、前端卡片防横溢护盾（`iframeOverflowGuard`）、功能型 iframe 免疫保护（`iframeLogicKeepAlive`）及零删 DOM「一键脱困」按钮。
- **深度管线加速**：`localStorage` 等值写入短路（`storageIoGuard`）、深卸载图片异步解码恢复（`decoding="async"`）与神经清道夫 1 秒防连点冷却。

## 黑匣子诊断日志（`lab` 专属）

打开控制台 → **「⌬ 遥测 → 黑匣子诊断日志」** 即可查看与导出：
- 固定双槽环形缓冲（当前槽 + 上次/闪退槽），单槽硬顶 `≤ 52 KB`，慢帧高峰零同步写盘，闪退重启自动保留现场。
- 自动根因识别（`autoFindings`）与严格隐私脱敏：绝不采集聊天正文、角色卡、提示词、密钥或主机域名。

## 分支文件结构与版本回退 (`dist/`)

```text
dist/
├── core.min.js               # 版本路由与防黑屏离线切换加载器
├── releases.json             # 当前通道清单（与 settings/releases.json 同步）
├── engine/
│   └── runtime.min.js        # v3.5.3 LAB 引擎核心运行时
├── theme/
│   └── modal-css.min.js      # 双形态控制台样式（由 core.min.js 按需加载）
├── settings/
│   ├── releases.json         # 在线检查更新清单（lab 通道读取源）
│   └── releases.min.js       # 本地版本元数据模块
└── versions/
    └── v3.5.0.min.js         # 正式版 v3.5.0 离线快照（支持面板内一键热切换对比）
```
