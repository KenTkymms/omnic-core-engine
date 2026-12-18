# 智械核芯 · 星仪重铸引擎 (Chrono Astrolabe Engine) `v1.0.2` (`experimental`)

面向桌面端与移动端的 **120Hz 零开销稳帧流畅引擎**——采用「引擎 / 美化 / 基本设置」模块化分层产物，坚持「纯事件驱动、零全局事件原型入侵、零后台空转」，提供双形态精密星仪控制台与**最近 3 个正式版离线回退**。

---

## 分支与安装

### 正式版（`main`）
打开 **扩展（Extensions）→ 安装扩展（Install Extension）**，粘贴仓库地址（分支留空即默认正式版）：

```text
https://github.com/KenTkymms/omnic-core-engine
```

### 实验分支（`experimental`）
- **已安装切分支**：在扩展管理列表中找到本扩展 → 点击 **切换分支（Branch）图标** → 选择 `experimental` → 刷新/重启。
- **全新安装**：粘贴上方地址，分支栏填 `experimental`。

---

## 分层产物结构 (`dist/`)

```text
dist/
├── core.min.js               # 轻量版本路由与离线回退加载器
├── releases.json             # 当前通道、版本号与正式版快照清单
├── engine/
│   └── runtime.min.js        # 引擎核心运行时
├── theme/
│   └── modal-css.min.js      # 双形态面板样式（按需懒加载，闭窗 0KB 驻留）
├── settings/
│   └── releases.min.js       # 版本元数据模块
└── versions/                 # 最近 3 个正式版离线快照
    └── v1.0.0.min.js
```

---

## 快捷键与逃生
- **唤出 / 恢复**：聊天框输入 `/omnic` 打开面板，`/omnic orb` 恢复悬浮球，`/omnic latest` 恢复最新版；扩展面板顶部亦有常驻一键入口。
- **关闭面板**：点击遮罩空白处、按 `ESC` 或移动端返回手势。
- **紧急跳过**：网址末尾追加 `?omnic_safe=1`。

---

## 版权声明
Copyright © 2026 **KenTkymms**. All Rights Reserved. 详见 [LICENSE](./LICENSE)。
