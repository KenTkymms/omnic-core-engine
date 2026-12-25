# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v3.8.5 LAB`

> **实验室分支（`lab`）** · 同步 `main v3.8.4` + Phase 2 二级按需懒加载分包（**67 项**开关 · 桌面端默认冷启动 **0 额外模块请求**）
> 模块哈希：`panel=4a0c69e6` · `diag=f0f23b7d` · `ui-fold=ce5a6d5f` · `hazard=861ce698`

## 分层目录 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与防黑屏切换加载器
├── releases.json             # 通道与回退快照清单
├── engine/
│   ├── runtime.min.js        # 核心运行时 (190.3 KB)
│   ├── panel.min.js          # 控制台渲染 + 描述 + 弹窗事件 (按需) · `4a0c69e6`
│   ├── diag.min.js           # 黑匣子 / 探针 / 存储与样式雷达 (按需) · `f0f23b7d`
│   ├── ui-fold.min.js        # 折叠三件套 / 搜索 / 扩展 UX 护盾 (按需) · `ce5a6d5f`
│   └── hazard.min.js         # 极危舱 / 静态模糊 / 管线可选加速 (按需) · `861ce698`
├── theme/modal-css.min.js    # 双形态面板样式
├── settings/                 # 版本通道元数据
└── versions/v3.8.4.min.js    # 零乱码自包含离线回退快照（零 404）
```

## `v3.8.5 LAB` 更新内容

1. **完整同步 `v3.8.4` 世界书 5 项升级（零乱码 / 零 `:has()`）**
   - 活节点引用 `wf_bar_el` + `wf_dedupe_bars()` 根治工具条重复增殖，条目列表晚挂载时自动归位至正上方；
   - 锁定世界书条目与表单容器宽度，消除展开态与折叠态卡片宽度不一致；
   - 极速同步一键展开/折叠（无 8ms 分片中断与“处理中…”卡死），并升级为**单次锚点相对滚动锁定**；
   - 条目备注框 `textarea[name="comment"]` 默认只读防误触，双击/双触解锁编辑，失焦自动复锁，禁用时全量解锁；
   - 仅允许按住三条杠（`.drag-handle`）拖拽排序，滑屏不误拖，且禁用时自动恢复原有 jQuery sortable 选项。
2. **二级按需懒加载分包（Phase 2）**
   - 将 `diag` / `ui-fold` / `hazard` 拆为按需懒加载 ES 模块，面板描述与弹窗事件收口进 `panel.min.js`，冷启动核心 `runtime.min.js` 从 `468.8 KB` 降至 **`190.3 KB`**；
   - 全部按需分包统一带 SHA-8 缓存戳、版本握手与单次失配重试防死循环；桌面端默认冷启动 **0 额外模块请求**，`charSearchImeDebounce` / `customCssHeal` / `bgWakeLock` / `bgAudioKeepAlive` / `bgHiddenSlim` / `longSessionReload` 均为事件驱动按需触发。
3. **关键 Bug 修复与回归保障**
   - 修复 `_bindHostEvents()` 引用未定义 `wi_bound` 导致宿主事件注册中断的隐患；
   - 修复 `_obsBus._syncObs` 重建观察器签名时 `takeRecords()` 漏记录、`_schedFlush` 销毁态守卫、`_syncChatObs` 替换 `#chat` 残留旧监听；
   - 修复 `_seLab` 内 `$(e)` 误用与 `getStats`/`getStatus` 代理一致性、`ov_open` 跨包桥接、`Ca()` 版本失配防三次重试、CSS 模板插值压缩丢失后置空格；
   - 修复 `main v3.8.4` 上传中出现的乱码字符并清除世界书 CSS 重引入的 `:has()`。

Copyright © 2026 **KenTkymms**. All Rights Reserved.
