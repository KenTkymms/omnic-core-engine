# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v4.2.3`

> **正式版分支（`main`）** · 模块化 `src/` + `esbuild` 可复现构建（公开仓库仅含编译产物 `dist/`，零源码外露） · 五包按需懒加载 · 桌面端与手机端默认冷启动 **0 额外模块请求** · **64 项**开关 · 0 `U+FFFD` · 0 `:has()` · 0 `setInterval` 劫持
> 模块哈希：`panel=ec8d9408` · `ui-fold=8971306f` · `hazard=b19d1a45` · `diag=177a89f6`

## 分层目录 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与防黑屏离线切换加载器 (7.3 KB)
├── releases.json             # 通道与回退快照清单
├── engine/
│   ├── runtime.min.js        # 核心运行时 (202.0 KB)
│   ├── panel.min.js          # 控制台 + 体检条 + 三段式 X 光 UI (按需) · ec8d9408 (167.0 KB)
│   ├── ui-fold.min.js        # 折叠三件套 / 搜索 / 扩展 UX 护盾 (按需) · 8971306f (81.9 KB)
│   ├── hazard.min.js         # 极危舱 / 静态模糊 / 精准脱壳 / 管线可选加速 (按需) · b19d1a45 (49.0 KB)
│   └── diag.min.js           # 黑匣子 / X 光瘦身与直接清理 / 切房抓捕器 (按需) · 177a89f6 (127.1 KB)
├── theme/modal-css.min.js    # 双形态面板样式（首开注入后常驻，0 :has()） (32.6 KB)
├── settings/                 # 版本通道元数据
└── versions/v3.8.4.min.js    # 零乱码自包含离线回退快照（零 404）
```

## `v4.2.3` 重点变化

1. **`src/` 模块化源码架构 + 静态/TDZ/回归全闭环**：49 个可读 ES 模块按职责分层维护，`esbuild` + `terser` 一键编译进 `dist/`，通过静态契约审计、AST TDZ 双扫及 **30 门全量回归测试**。
2. **TauriTavern `v2.5.1` 深度适配**：有界虚拟化 `#chat` 全链零触碰、Shadow DOM CodeMirror 编辑器（`.tt-codemirror-editor`）全模块兼容、动态响应 `generation_notifications_enabled` 开关、iOS WebKit `5M` / Chromium `10M` 本地存储阈值自适应、系统返回键桥安全协同。
3. **保活与后台提醒可靠性闭环**：`bgWakeLock` 与 `bgAudioKeepAlive` 全平台统一默认关闭（零意外耗电与冷启动零拉起），修复首次生成懒加载竞态、切回前台静音轨恢复、`audioSession` 原值还原与 `syncConfig` 状态同步；默认开启的 `bgDoneAlert` 在未开保活时亦完整生效。
4. **插件顺滑防护与诊断雷达**：进房 400ms 静默着陆窗（`st-oce-entering`）、滑屏/打字态浮层去过渡、重型浮层底层去滤镜、闭合抽屉动效静音、通用 `<head> <style>` 同值写入短路盾；按需加载 `diag.min.js` 提供进房 1s 画像、DOM 增量对比、图解码显存估算、事件监听归属预警、扩展配置只读深层下钻与三段式聊天体积 X 光直接清理/撤回。

Copyright © 2026 **KenTkymms**. All Rights Reserved.
