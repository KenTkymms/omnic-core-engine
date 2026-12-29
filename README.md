# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v5.1.0`

> **正式版分支（`main`）** · 按需懒加载 · 桌面端与手机端默认冷启动低开销 · 零 `fetch`/`XHR` 劫持 · 零 `eval()` · 零 `setInterval` 劫持
> 模块哈希：`panel=fabdc602` · `ui-fold=f3dac71a` · `hazard=d2e249cd` · `diag=a6eb2f76` · `event-gate=5871213a`

## 分层目录 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与防黑屏离线切换加载器 (54.7 KB)
├── releases.json             # 通道与回退快照清单
├── engine/
│   ├── runtime.min.js        # 核心运行时 (471.3 KB)
│   ├── registry.min.js       # 功能注册表内核（131 键单一事实源 + 错误隔离 + 迁移） (33.0 KB)
│   ├── panel.min.js          # 控制台 + 体检条 + 三段式 X 光 UI (按需) · fabdc602 (341.8 KB)
│   ├── ui-fold.min.js        # 折叠三件套 / 搜索 / 扩展 UX 护盾 (按需) · f3dac71a (199.1 KB)
│   ├── hazard.min.js         # 极危舱 / 静态模糊 / 精准脱壳 / 管线可选加速 (按需) · d2e249cd (234.5 KB)
│   ├── diag.min.js           # 黑匣子 / X 光瘦身与直接清理 / 切房抓捕器 (按需) · a6eb2f76 (404.1 KB)
│   ├── event-gate.min.js     # 插件事件门禁与进房事件分帧安全区 (按需) · 5871213a (97.3 KB)
│   ├── delete-undo.min.js    # 误删回复撤销（默认开，昼夜主题自适应） (28.7 KB)
│   ├── preset-groups.min.js  # 预设条目手动分组（按需，新旧 TT / 经典 ST 双适配） (68.7 KB)
│   ├── gen-sound.min.js      # 生成完成提示音（按需） (16.5 KB)
│   ├── edit-scroll.min.js    # 编辑楼层防跳守卫（按需激活、零闲置监听、自动让权） (22.3 KB)
│   └── char-debounce.min.js  # 角色搜索防抖（按需，仅 ST 端显示生效） (15.6 KB)
├── theme/modal-css.min.js    # 双形态面板样式（首开注入后常驻，0 :has()） (35.8 KB)
├── settings/                 # 版本通道元数据
└── versions/                 # 自包含离线回退快照（v5.0.3 + v4.2.5，零外部依赖）
```

## `v5.1.0` 重点变化

1. **架构内核升级（`registry.min.js`）**：131 个设置键单一事实源，面板分组计数、白名单、danger 表与配置迁移均由注册表派生，并补齐子模块 `sync` 错误隔离。
2. **预设条目分组（默认关，新旧 TT Canary & 经典酒馆双适配）**：
   - 修复 TT Canary `#renderListRows()` 清理分隔线后节点导致的误降级跳顶，组行统一锚定在 `.completion_prompt_manager_list_separator` 之前，保留原生 4 列 Grid 与视觉聚拢折叠。
   - 修复 `.omnic-pg-nodrag` 误伤条目行 `pointer-events` 导致的无法勾选与发灰；移除冗余全局捕获盾与每行 12 监听，勾选改为原地更新不重建 DOM。
   - 底部整理栏与弹层完整跟随星仪暗金黑曜 / 象牙钛瓷（`html.st-oce-day`）昼夜主题并隔离宿主文字覆盖。
   - 同步外部搜索清空事件并固定顶栏顺序，观察器收窄到预设容器且 `localStorage` 缓存；精简面板介绍，不出现外部插件名。
3. **体验与稳定性增强**：
   - **误删回复撤销**（默认开）：删楼 / 删 swipe 后 9 秒内可数据层撤销恢复，修补昼夜主题提示条配色并免疫 `dryRun` 试算误清。
   - **生成完成提示音**（默认关）：与后台完工提醒/系统通知去重不双响，修补 `dryRun` 交错漏播。
   - **编辑楼层防跳守卫**（仅编辑聊天楼层时按需激活）：移除非编辑态常驻全子树观察器与滚动/视口监听，闲置期零开销；与三连击正文编辑协同不冲突（防止双重拉扯），并接入通用外部键盘/滚动护盾自动让权。
   - **角色搜索防抖分端治理**：仅在 SillyTavern 网页端显示与生效（并优化观察器 O(1) 短路与节流）；TauriTavern 端自动隐藏、禁用且绝不加载模块，常驻中文拼音组字护盾双端保留。
4. **双版本离线回退（`v5.0.3` + `v4.2.5`）**：将 `v5.0.3` 合并打包为自包含离线回退快照，与 `v4.2.5` 共同作为稳定版离线回退目标（替换更早的 `v3.8.4` 与冗余 `v4.2.3`）。

Copyright © 2026 **KenTkymms**. All Rights Reserved.
