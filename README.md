# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v5.0.12-test`

> **测试版（experimental 通道）** · 六包按需懒加载 · 桌面端与手机端默认冷启动 **0 额外模块请求** · 零 `fetch`/`XHR` 劫持 · 零 `eval()` · 零 `setInterval` 劫持
> 模块哈希：`panel=a607fe70` · `ui-fold=a7dbae3b` · `hazard=1b8756f2` · `diag=0c77b6bb` · `event-gate=5d7b0aa1`

## 分层目录 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与防黑屏离线切换加载器 (54.7 KB)
├── releases.json             # 通道与回退快照清单
├── engine/
│   ├── runtime.min.js        # 核心运行时 (473.3 KB)
│   ├── panel.min.js          # 控制台 + 体检条 + 三段式 X 光 UI (按需) · a607fe70 (342.9 KB)
│   ├── ui-fold.min.js        # 折叠三件套 / 搜索 / 扩展 UX 护盾 (按需) · a7dbae3b (199.2 KB)
│   ├── hazard.min.js         # 极危舱 / 静态模糊 / 精准脱壳 / 管线可选加速 (按需) · 1b8756f2 (234.5 KB)
│   ├── diag.min.js           # 黑匣子 / X 光瘦身与直接清理 / 切房抓捕器 (按需) · 0c77b6bb (404.1 KB)
│   ├── event-gate.min.js     # 插件事件门禁与进房事件分帧安全区 (按需) · 5d7b0aa1 (97.3 KB)
│   ├── registry.min.js       # 功能注册表内核 (33.3 KB)
│   ├── delete-undo.min.js    # 误删回复撤销 (28.7 KB)
│   ├── preset-groups.min.js  # 预设条目手动分组 (按需) (68.7 KB)
│   ├── gen-sound.min.js      # 生成完成提示音 (按需) (16.5 KB)
│   ├── char-debounce.min.js  # 角色搜索防抖 (按需，仅 ST 端显示生效) (15.6 KB)
│   ├── edit-scroll.min.js    # 编辑楼层防跳守卫 (按需激活、零闲置监听) (22.3 KB)
├── theme/modal-css.min.js    # 双形态面板样式（首开注入后常驻，0 :has()） (35.8 KB)
├── settings/                 # 版本通道元数据
└── versions/                 # 自包含离线回退快照（v4.2.5 + v3.8.4，零外部依赖）
```

## `v5.0.12-test` 重点变化（测试版）

1. **新增「iOS 滚屏防黑块护盾」（默认关，仅 iOS/WebKit 显示，纯 CSS 零侵入）**：
   - 位置：流畅/性能 → 画面与排版 → `iOS 滚屏防黑块护盾`（`iosScrollShield`）；Android/桌面端自动隐藏并强制禁用，零变化。
   - 作用：在非虚拟化 `#chat` 上覆写历史楼层 `content-visibility: visible !important; contain: none !important`，解除外部 `content-visibility: auto`，并减负非尾楼 `backdrop-filter / box-shadow / text-shadow / filter / will-change`（不碰 `.mes` 的 `transform`，保护前端卡 `position: fixed`）；开启原生虚拟化或外部楼层优化时自动让权。
2. **WebKit 基础显存减负与防旧缓存**：
   - 在 `st-oce-webkit` 下跳过 `gpuScrollBoost` 给 `#bg1` 加的全屏 `translateZ(0)` 与非尾楼 `contain: style`；归一化 `host.platform` 大小写。
   - `core.min.js` 正常启动加载 `runtime.min.js` 补上 `?v=版本号`，彻底避免 iOS Safari 更新测试版后命中旧缓存。
3. 注册表 132 键，面板开关共 78 条（非 WebKit 隐藏本项，保持 77/76 不变）。
## `v5.0.11-test` 重点变化（测试版）

1. **iOS / WebKit 快速惯性滚屏空白块适配**：
   - 新增精确 `isWebKit` 引擎探测并在 `<html>` 挂载 `st-oce-webkit`。
   - 在 WebKit 引擎（iPhone/iPad/macOS Safari 与 iOS TT）自动旁路全部 `content-visibility: auto` 规则（离屏历史楼层 `.st-oce-tt-dormant`、长列表隔离、超长楼分段、世界书折叠）及高度预热内联写入，并将 `IntersectionObserver` `rootMargin` 扩至 `1400px`（离屏 iframe/媒体/动画降载照常保留）。
   - **Android（Chromium WebView）与桌面 Chrome/Edge 行为 100% 保持不变**。
   - 面板中「超长楼屏外段落不渲染」「楼层高度零重排预热」在 WebKit 下自动标记避让。
2. **合入编辑楼层防跳守卫重构与三项稳定性修复**：
   - `edit-scroll.min.js` 移除非编辑态常驻 `#chat` `MutationObserver` 与滚动监听，与三连击编辑协同不冲突并接入外部键盘护盾让权。
   - `delete-undo.min.js` 提示条修复昼夜主题配色；`char-debounce.min.js` 增加 O(1) 观察器短路与 100ms 节流（TT 端隐藏禁用不变）。
3. 现有功能零丢失（金标准 77 条目；`charSearchDebounce` 仅 ST 端显示生效，TT 端隐藏禁用）。
## `v5.0.10-test` 重点变化（测试版）

1. **预设分组 Enter 修复**：新建/改名分组弹层拦截 Enter/Esc，手机键盘“完成”等同保存并停留预设页，空名报错留弹层，Esc 只关弹层；保存/取消并排、弹层盖过悬浮球、顶栏窄屏紧凑。
2. **编辑滚动去重**：用户真机验证「编辑楼层禁用自动滚动」关着编辑也不滚动、与三连击自带防跳重复，已移除该开关，其更稳的不滚动逻辑完善后并入核心无条件生效（原生编辑预记录锚点、键盘 resize 续窗、用户滚动取消、编辑中不回顶、超频/柏宝箱守卫让权），与三连击防跳同一锚点不双写。
3. **保留 5.0.7 修复**：四扩展真机共装让权与 tavern-sprint 让权检测修复不丢失。
4. 现有功能零丢失（金标准 77 条目，移除重复开关后 78→77；`charSearchDebounce` 仅 ST 端显示生效，TT 端自动隐藏并禁用）。保留 v4.2.5 离线回退快照；v3.8.4 条目同此前现状（包内无此文件，覆盖仓库安装保留原有文件）。

## `v5.0.5-test` 重点变化（测试版）

1. **预设条目手动分组**：预设条目可手动分组整理，开关默认关。
2. **生成完成提示音**：生成完成时播放提示音，开关默认关。
3. **编辑楼层禁用自动滚动**：编辑楼层时禁用自动滚动，开关默认关。
4. **角色搜索防抖**：角色搜索输入防抖，开关默认关。
5. **0 侵入与双适配**：不写预设文件，不改 TT 原生酒馆；老/新 TT 双适配。
6. 现有功能零丢失（金标准 78 条目）。保留 v4.2.5 离线回退快照；v3.8.4 条目同此前现状（包内无此文件，覆盖仓库安装保留原有文件）。

## `v5.0.4-test` 重点变化（测试版）

1. **功能注册表内核**：新增 `dist/engine/registry.min.js` 单一事实源（128 个设置键声明），面板分组计数、键集合、danger 表由注册表派生，与 v5.0.3 手写清单逐项一致（金标准 diff）；新增功能只加一条声明，计数/白名单自动跟随。
2. **误删回复撤销**：新增 `dist/engine/delete-undo.min.js` 样板模块，体验区防误触分组开关 `deleteUndoGuard`（默认开）：删楼/删 swipe 后 9 秒内可撤销真恢复（含 swipe 与附件数据），继续发送或生成即清除快照，关开关零残留。
3. **错误隔离与 config 迁移**：sync 调度表外裸奔点补隔离，单个功能抛错不串倒其余；config 版本迁移（renamedFrom/since）由注册表声明驱动。
4. **存量修复**：core 版本切换 owner 未定义、runtime 模块加载警告 orb 引用未定义、panel X 光输入 isComposing TDZ 三处修复。
5. 现有功能零丢失：73 个面板开关、127 个默认配置键、分组计数与白名单与 v5.0.3 逐项对齐（仅新增删楼撤销一项）。保留 v4.2.5 离线回退快照；v3.8.4 条目同 v5.0.3 现状（包内无此文件，覆盖仓库安装保留原有文件）。

Copyright © 2026 **KenTkymms**. All Rights Reserved.
