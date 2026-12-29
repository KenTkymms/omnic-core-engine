# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v5.2.0`

> **正式版分支（`main`）** · 按需懒加载 · 桌面端与手机端默认冷启动低开销 · 零 `fetch`/`XHR` 劫持 · 零 `eval()` · 零 `setInterval` 劫持
> 模块哈希：`panel=430eb7f1` · `ui-fold=a6cd2407` · `hazard=0235e806` · `diag=888e5b01` · `event-gate=238c0ee7`

## 分层目录 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与防黑屏离线切换加载器 (54.5 KB)
├── releases.json             # 通道与回退快照清单（3 槽：5.2.0 / 5.1.0 / 5.0.3）
├── engine/
│   ├── runtime.min.js        # 核心运行时 (480.5 KB)
│   ├── registry.min.js       # 功能注册表内核（137 键单一事实源 + 错误隔离 + 迁移） (38.1 KB)
│   ├── panel.min.js          # 控制台 + 体检条 + 三段式 X 光 UI (按需) · 430eb7f1 (349.0 KB)
│   ├── ui-fold.min.js        # 折叠三件套 / 搜索 / 扩展 UX 护盾 (按需) · a6cd2407 (199.7 KB)
│   ├── hazard.min.js         # 极危舱 / 静态模糊 / 精准脱壳 / 管线可选加速 (按需) · 0235e806 (234.4 KB)
│   ├── diag.min.js           # 黑匣子 / X 光瘦身与直接清理 / 切房抓捕器 (按需) · 888e5b01 (405.5 KB)
│   ├── event-gate.min.js     # 插件事件门禁与进房事件分帧安全区 (按需) · 238c0ee7 (98.4 KB)
│   ├── delete-undo.min.js    # 误删回复撤销（默认开，支持落盘失败重试与昼夜主题） (34.5 KB)
│   ├── preset-groups.min.js  # 预设条目手动分组（按需，新旧 TT / 经典 ST 双适配） (72.4 KB)
│   ├── gen-sound.min.js      # 生成完成提示音（按需，报错无变更不响） (17.4 KB)
│   ├── char-debounce.min.js  # 角色搜索防抖（按需，仅 ST 端显示生效） (15.5 KB)
│   ├── edit-scroll.min.js    # 编辑楼层防跳守卫（按需激活、零闲置监听） (23.0 KB)
│   ├── string-intern.min.js  # 长聊内存去重（按需，默认关） (25.9 KB)
│   └── companion.min.js      # 指定插件协同四开关（按需，检到对应插件才显示） (21.0 KB)
├── theme/modal-css.min.js    # 双形态零负担面板样式（0 :has() / 0 backdrop-filter） (38.9 KB)
├── settings/                 # 版本通道元数据
└── versions/                 # 自包含离线回退快照（v5.1.0 + v5.0.3，零外部依赖）
```

## `v5.2.0` 更新说明

- **功能转正**：合入 iOS/WebKit 全量 `content-visibility: auto` 旁路与 `iosScrollShield`（默认关，非 WebKit 隐藏强关）、`core.min.js ?v=` 防缓存、长聊内存去重（`strInternPair`，默认关）、指定插件协同四开关（默认关，启动检测显隐）以及零负担双形态控制台美化（修复 `\n`/`n` 漏渲染、内联 `<style>` 未闭合括号、外框 `padding` 与白日标签对比度）。
- **存量修复（M1–M3 / L1–L21 / S1–S3 全 27 条）**：集中修复 `delete-undo` swipe/楼层落盘失败保留重试与 toast 置顶、`preset-groups` 元素身份校验/fallback 去重/存储失败显式提示与跨标签页同步/控制判定与长按保护、全组残留误报 DOM+全局+禁用三态校验、`edit-scroll` dryRun 过滤、Studio 晚挂载重探与负结果 2s 退避、`guardSwipeRegen` chat 数据末位判定、`diagLogEnabled` 总开关门控、懒加载竞态与句柄清理、`companion` 500 上限还原与手动停止不报账、`string-intern` 冷楼分离、`event-gate` 200 上限淘汰与关门不补跑旧房、`gen-sound` 报错无变更不响与 1s 轮询、`char-debounce` 去 `stopImmediatePropagation`、剪贴板重挂兜底与一键脱困记录清理。
- **离线回退**：保留 `v5.1.0`（完整自包含 11 模块快照）与 `v5.0.3` 自包含离线回退快照，3 槽顺延为 `5.2.0 / 5.1.0 / 5.0.3`。
- **已知残留 / 未验说明**：详见随包交付报告（Android/iOS 本体、ST 网页本体、bounded 虚拟列表与六扩展逐一共装等真机面请以实机复核为准）。

Copyright © 2026 **KenTkymms**. All Rights Reserved.
