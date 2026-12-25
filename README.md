# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v4.0.5 LAB`

> **实验室分支（`lab`）** · 基于 `main v4.0.0` 热修版演进（五包按需懒加载 · 桌面端与手机端默认冷启动 **0 额外模块请求** · **64 项**开关 · 0 `U+FFFD` · 0 `:has()` · 0 `setInterval` 劫持）
> 模块哈希：`panel=2d638aac` · `ui-fold=e90ff921` · `hazard=eac61581` · `diag=d7f221a3`

## 分层目录 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与防黑屏离线切换加载器
├── releases.json             # 通道与回退快照清单
├── engine/
│   ├── runtime.min.js        # 核心运行时 (198.4 KB)
│   ├── panel.min.js          # 控制台 + 体检条 + 体积透视/抓捕器 UI (按需) · `2d638aac`
│   ├── ui-fold.min.js        # 折叠三件套 / 搜索 / 扩展 UX 护盾 (按需) · `e90ff921`
│   ├── hazard.min.js         # 极危舱 / 静态模糊 / 精准脱壳 / 管线可选加速 (按需) · `eac61581`
│   └── diag.min.js           # 黑匣子 / X 光无损瘦身导出 / 切房慢扩展抓捕器 (按需) · `d7f221a3`
├── theme/modal-css.min.js    # 双形态面板样式（首开注入后常驻）
├── settings/                 # 版本通道元数据
└── versions/v3.8.4.min.js    # 零乱码自包含离线回退快照（零 404）
```

## `v4.0.5 LAB` 重点升级

1. **全生态真让权 = 真解绑（0 空转监听）**：
   - `oo()` / `_syncChatObs()` / `Un()` / `Vn()` 与动态楼层事件全面接入 `hasExternalFloorOpt` 真解绑，外部楼层优化或 TT 有界虚拟化开启时彻底撤除 `#chat` 的 `scroll` / `IntersectionObserver` / `MutationObserver` 与楼层事件。
   - 补全 `Mobile-Focus-Interceptor`（聚焦/抽屉/粘贴/`:has()`）、`cocktail-plus` 全子插件（UI 动画/世界书精简/保存防阻塞）、`Pretext` 虚拟滚动、`TavernSprint`、`BetterTavernUI` 返回键及 `APP_READY` `hljs` 避让。
   - 合并 3 对重复生成监听，将 3 个非核心消息监听下沉至 `ui-fold.min.js` 按需绑定。
2. **iOS / WebKit 专项补齐**：
   - 在无 `performance.memory` 的 iOS WKWebView 下启用代理压测模型（90s 冷却 + 严避 TT 虚拟化、外部楼层与 ER 托管 iframe）。
   - 黑匣子看门狗冻结并入阻塞统计，并新增「闪退前卡死」「TT 长聊未开虚拟化」「重叠优化插件」「单键配置/存储过重」自动诊断。
3. **聊天体积 X 光透视 + 结构无损瘦身导出（`.jsonl` 副本）**：
   - 全量位于懒加载 `diag.min.js`，只读导出新文件副本、**绝不改原档、一字不改记忆标签/世界书绑定/隐藏总结楼/其他 `extra` 数据**。
   - 完整适配 TT `cold_swipes_enabled`（自动清理 `tt_swipe_cold` 句柄、杜绝 `null` 空洞）与 MVU `swipe_id` 数组对齐；可选清旧楼 MVU 快照（完整保留第 0 楼 + 最新 3 楼全部键）、旧楼 `extra.reasoning`、旧楼 `<think>/<thinking>` 草稿标签与按近 N 楼分卷导出。
4. **切房错峰卸压 + 单次按需切房慢扩展抓捕器 + 面板高危长聊体检条**：
   - `CHAT_LOADED` 预清自身缓存、错峰延后非关键后处理，严禁触碰 TT 软停泊池 `#tt-embedded-runtime-iframe-parking-lot`。
   - 遥测内新增单次按需 `CHAT_CHANGED` 慢扩展抓捕器（测完即还原、0 常驻、不改 `events` 数组）。
   - 面板顶部按需显示可关闭的高危长聊体检条，一键直达 TT 原生虚拟化设置或体积透视。

Copyright © 2026 **KenTkymms**. All Rights Reserved.
