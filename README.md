# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v4.2.0 LAB`

> **实验室分支（`lab`）** · 模块化 `src/` + `esbuild` 可复现构建（公开仓库仅含编译产物 `dist/`，零源码外露） · 五包按需懒加载 · 桌面端与手机端默认冷启动 **0 额外模块请求** · **64 项**开关 · 0 `U+FFFD` · 0 `:has()` · 0 `setInterval` 劫持
> 模块哈希：`panel=6e893b07` · `ui-fold=5220aaa4` · `hazard=13cb8b7a` · `diag=cf79791c`

## 分层目录 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与防黑屏离线切换加载器 (7.3 KB)
├── releases.json             # 通道与回退快照清单
├── engine/
│   ├── runtime.min.js        # 核心运行时 (198.8 KB)
│   ├── panel.min.js          # 控制台 + 体检条 + 三段式 X 光 UI (按需) · 6e893b07 (160.7 KB)
│   ├── ui-fold.min.js        # 折叠三件套 / 搜索 / 扩展 UX 护盾 (按需) · 5220aaa4 (80.2 KB)
│   ├── hazard.min.js         # 极危舱 / 静态模糊 / 精准脱壳 / 管线可选加速 (按需) · 13cb8b7a (45.6 KB)
│   └── diag.min.js           # 黑匣子 / X 光瘦身与直接清理 / 切房抓捕器 (按需) · cf79791c (116.5 KB)
├── theme/modal-css.min.js    # 双形态面板样式（首开注入后常驻，0 :has()） (32.5 KB)
├── settings/                 # 版本通道元数据
└── versions/v3.8.4.min.js    # 零乱码自包含离线回退快照（零 404）
```

## `v4.2.0 LAB` 重点变化

1. **`src/` 模块化源码仓库重构**：全面告别单行压缩文件正则硬切，45 个可读 ES 模块按 `shared/`、`theme/`、`core/`、`runtime/`、`panel/`、`ui-fold/`、`hazard/`、`diag/` 分层维护，由 `esbuild` 一键编译生成 `dist/`。
2. **集中式契约与防错护栏**：`lazy-contract.js` 统一管理全部懒加载代理与兜底方法；编译期注入版本号、通道与 4 组 SHA-8 缓存戳；内置静态契约审计与 TDZ 双扫；修复 `ui-fold` `readPos` 跳楼未解构 `wo` 的隐藏问题。
3. **完整继承 `v4.1.2` 全量特性与安全闭环**：聊天体积 X 光与直接清理（不导出）/ 撤回、`TavernDB_ACU_*` 永久锁定、TT `ctx.saveChat()` 0 参数合约、经典 ST 作用域 `fetch` 观测与 `chatLoadFailed` 防永挂、全生态真解绑、iOS 代理压测与 27 门全量回归测试。

Copyright © 2026 **KenTkymms**. All Rights Reserved.
