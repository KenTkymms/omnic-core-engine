# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v4.1.2`

> **正式版分支（`main`）** · 五包按需懒加载 · 桌面端与手机端默认冷启动 **0 额外模块请求** · **64 项**开关 · 0 `U+FFFD` · 0 `:has()` · 0 `setInterval` 劫持
> 模块哈希：`panel=43098fdc` · `ui-fold=1f9e2cdb` · `hazard=0a91717f` · `diag=7ab192d5`

## 分层目录 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与防黑屏离线切换加载器
├── releases.json             # 正式版通道与回退快照清单
├── engine/
│   ├── runtime.min.js        # 核心运行时 (199.4 KB)
│   ├── panel.min.js          # 控制台 + 体检条 + 三段式 X 光 UI (按需) · 43098fdc
│   ├── ui-fold.min.js        # 折叠三件套 / 搜索 / 扩展 UX 护盾 (按需) · 1f9e2cdb
│   ├── hazard.min.js         # 极危舱 / 静态模糊 / 精准脱壳 / 管线可选加速 (按需) · 0a91717f
│   └── diag.min.js           # 黑匣子 / X 光瘦身与直接清理 / 切房抓捕器 (按需) · 7ab192d5
├── theme/modal-css.min.js    # 双形态面板样式（首开注入后常驻，0 :has()）
├── settings/                 # 版本通道元数据
└── versions/v3.8.4.min.js    # 零乱码自包含离线回退快照（零 404）
```

## `v4.1.2` 正式版亮点

1. **聊天体积 X 光透视 + 直接清理（不导出）+ 本会话一键撤回**：三段式清爽排版，一键识别冗余刷卡副本、已知快照膨胀与第三方插件大键；永久锁定核心结构、世界书、`storySummary.json`、`extra.memory` / `is_ejs_processed` / `baibai_book` / `bbs_hidden` 与全部 `TavernDB_ACU_*` 数据库键。
2. **真机与数据安全全闭环**：修复 TauriTavern `ctx.saveChat` 0 参数调用合约与长报错 Toast 圆角；经典 ST 启用作用域 `fetch` 失败观测（含 integrity 冲突覆盖重试放行、暂停保存检测与 `chatLoadFailed` 防永挂超时解锁）；TT 冷存刷卡备份优先走官方 `api.chat` 读取完整磁盘记录；`O(n)` `_iterTags` 消除正则 ReDoS；异步分片 `scanAsync` / `exportSlimAsync` 与 64 位双哈希确认签名。
3. **全生态真让权 & TT/ST 深度对齐**：支持 MFI、鸡尾酒+ 子插件、Pretext、TavernSprint、BetterTavernUI 真解绑（0 空转）；iOS/WebKit 代理压测补盲；世界书标题防误触双击编辑提示与还原。

> 说明：TauriTavern 存盘失败由宿主原生 IPC 抛错直接捕获并回滚；经典网页版 SillyTavern 由作用域 `fetch` 观测捕获；未闭合三反引号代码块按酒馆 AI 容错设计不吞噬后续标签。

Copyright © 2026 **KenTkymms**. All Rights Reserved.
