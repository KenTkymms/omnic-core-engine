# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v1.0.3` (`experimental`)

面向桌面端与移动端的 **120Hz 零开销稳帧流畅引擎**——采用「引擎 / 美化 / 基本设置」模块化分层架构，支持**实验版与最近 3 个正式版离线双向切换**，专注移动端长对话丝滑滚屏与全插件生态零冲突协同。

---

## 分支与安装

### 正式版（`main` · `v1.0.2`）
打开 **扩展（Extensions）→ 安装扩展（Install Extension）**，粘贴仓库地址（分支留空即正式版）：

```text
https://github.com/KenTkymms/omnic-core-engine
```

### 实验分支（`experimental` · `v1.0.3`）
- **已安装切分支**：在扩展管理列表中找到本扩展 → 点击 **切换分支（Branch）** → 选择 `experimental` → 刷新/重启。
- **全新安装**：粘贴上方地址，分支栏填 `experimental`。

---

## 分层产物结构 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与双向离线切换加载器
├── releases.json             # 当前通道、实验版与正式版离线快照清单
├── engine/
│   └── runtime.min.js        # 引擎核心运行时
├── theme/
│   └── modal-css.min.js      # 双形态面板样式（按需懒加载，闭窗 0KB 驻留）
├── settings/
│   └── releases.min.js       # 版本元数据模块
└── versions/                 # 最近 3 个正式版离线快照
    ├── v1.0.2.min.js
    └── v1.0.0.min.js
```

---

## `v1.0.3` 实验版更新亮点
- **实验版 ⇄ 正式版双向自由切换**：在实验分支回退至任意正式版后，「版本切换」卡片仍完整保留实验版与正式版列表可随时一键切回；回退至旧版 `v1.0.0` 时自动挂载独立抗刷新恢复栏，不受异步重绘影响。
- **消除手机端滚屏顿挫**：移除 `#chat` 强制合成隔离与移动端背景层显存冗余，修复移动端静态模式下离屏楼层未预热导致单次滑动同时唤醒多楼的跳帧卡顿；彻底移除全局 `touchmove` 120Hz 主线程派发，并拉高状态栏节点卸载滞回距离与防滚屏期误唤醒冻帧动画。

---

## 快捷键与逃生
- **唤出 / 恢复**：聊天框输入 `/omnic` 打开面板，`/omnic orb` 恢复悬浮球，`/omnic latest` 恢复最新版；扩展面板顶部亦有常驻一键入口。
- **关闭面板**：点击遮罩空白处、按 `ESC` 或移动端返回手势。
- **紧急跳过**：网址末尾追加 `?omnic_safe=1`。

---

## 版权声明
Copyright © 2026 **KenTkymms**. All Rights Reserved. 详见 [LICENSE](./LICENSE)。
