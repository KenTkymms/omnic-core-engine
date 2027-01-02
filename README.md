# 智械核芯 · 星仪引擎（omnic-core-engine）

- 当前版本：**v6.7.7 LAB（experimental）** · 更新日期：2027-01-02
- 构建形式：**标准语法 AST 压缩构建版（零混淆、零代码注释）**（esbuild AST 级压缩，无控制流平坦化 / 无字符串加密）
- 访问说明：含 `lab` 分支口令门禁（`dist/core.min.js`），基于 v6.7.6 LAB（v6.7.5 `main`）构建，兼容新老版本 TauriTavern（含 v2.5.1 / Canary）、经典 SillyTavern 与远程云酒馆
- 离线回退快照：`v6.5.1.min.js`、`v5.2.0.min.js`（`dist/versions/`）
- 发行包总大小：**4.35 MiB**（`dist/` 与根目录元数据合计；`dist/versions/` 严格 1:1 对齐 `releases.json`，仅含 `v6.5.1` 与 `v5.2.0`）

## v6.7.7 更新要点

v6.7.7 LAB（experimental 分支 · 基于 v6.7.6 LAB · 标准语法 AST 压缩构建版（零混淆、零代码注释） · 含口令门禁 · 常规与体验区严格 0 侵入，极致区按需入侵）：①【核心/门禁/清理/注册表】core.min.js 修复无效 ?omnic_ver= 参数绕过口令门（仅已列快照与有 pin 时的 latest 免门），onClean 清理清单补全极致表/presetGroups/hostBackup/hzSkipSid/hz-boot/草稿/flight/auth/lease/eco-store 与 IDB，口令框补 Escape（含 IME 守卫）与 pointerdown 遮罩起点校验，boot 失败递归加 1 次上限；registry.min.js 修复 iosScrollShield 默认值被 migrateConfig 顶掉并补齐 welcomeRecentDirectOpen；②【运行时/流式/群聊/探针】runtime.min.js 统一极致表 version===1 校验，冷启动后开总开关不绕过 watchdog 布防，懒加载超时放宽至 12s 并保留迟到完成的模块，启动时异步拉取 TT 设置 IPC（状态翻转重同步），补充 GROUP_WRAPPER_STARTED/FINISHED 群聊整轮收尾延迟、quiet-only 180s 看门狗与栈过期对账、75→150 慢速收尾轮询延长，eventSource.on 改 try/catch 后再记入 Ge 防死监听，guardSwipeRegen 未知 swipe_id 返回 false 并按语义 mesId 确认，yield 缓存改 5s TTL、禁用名单统一大小写去前缀归一化；③【诊断/回收站/导入导出/保护正则】diag.min.js vaultDeleteOrphans 返回 evicted[] 并如实上报 saveSettings 异常，vaultRestore 恢复前自动备份现值并在保存失败时回滚内存，importExtSetting 改 async 先入回收站备份再 await saveSettings 并如实返回 rollbackAvailable，vaultImport 改合并模式并重算字节/钳制过期时间/限制单项体积，保护正则统一补齐 st[-_]read[-_]delta、st[-_]sync、omnic_dc_auth_ver 与各主流避让插件键，twintail-plugin:run-history 移出自动可删白名单，补齐裸 token/key 与 wss:// 脱敏及 Sidecar 回滚切房保护，scanPlugins 补齐 ST-Read-Delta/st-sync/ST-Manual-Saver；④【面板/版本/直更】panel.min.js 修复版本不匹配 _panelMismatchRetried 死兜底，极致区补隐藏已开汇总行、总计数含隐藏项、δ 熔断真关极致并列清单、其它挡位提示极致仍开、一键全关回读校验、watchdog 横幅补「恢复原开启项」，缺失快照行改禁用提示不再静默移除，预设分组导出清洗上限放宽至 512 并纳入预览标签与确认指纹，直更租约回读校验与未来时间戳失效、双副本并存中止直更、manifest 未核对 fail-closed、busy 240s/60s 超时自愈，修正 17→18 项文案、清理死入口 goto-probe-center 与跨页串话 chip、修复 bgStormGuard 状态映射与复扫失败 0.00 MB 文案，移除空表对新手引导的误抑制；⑤【极致与体验子模块】extreme-table/peers 补齐避让消失自动重挂、per-signal try/catch、ST-Read-Delta merge=off 总闸、st-sync 异步探针保守让权、RedBird rbChatGuard 按开关判定、LightBoat 旧键保守默认、cocktail 去总开关一票否决与 saveUnblocker !==false、ST-Manual-Saver 警告不被遮蔽；legacy-host-accel e11 sync 复查前移；save-gzip 丢弃旧版陈旧明文回退；worldinfo-save-guard 补齐导入/重命名/新建 pre-flush 与去重失效、settings:main 不做完成态去重、Enter 补 IME 守卫；save-coalesce 缺 file_name 直通、补角色变更 pre-flush 15s 超时及失败上报；stream-takeover tick 代次防 stop 后回刷；reasoning-regex-gate 200ms pending 定时 flush；companion stopped 绑定单轮；gen-sound 群聊 wrapper 与并行 quiet 防误响；preset-groups 修复 #stm-preset-dock 死分支与 RedBird/IME/pointerdown；ui-fold 补 WI 标题锁 IME Esc、st-mate/RedBird 预设让权与 quiet 防打断；hidden-floor 补 Esc/pointerdown/16px；delete-undo bounded 托管面不手改 mesid；hazard 补前台恢复 retryCount 重置、pageshow ambient 重申、视频倍速还原与 rbThinkFold 让权；cdn-cache-breaker/image-downscale 修异步卸载回填、重复 load 监听与 #chat 重建重绑；edit-scroll 补 bai-bai-toolkit 与精准 overclock 禁用正则；打包脚本新增 versions 1:1 孤儿校验并统一 MiB 口径。

## 5 个懒加载模块校验哈希（SHA-256 前 8 位）

| 模块 | 文件 | 体积 | SHA-256[:8] |
|---|---|---|---|
| `diag` | `dist/engine/diag.min.js` | 285.3 KB | `e225fee4` |
| `uifold` | `dist/engine/ui-fold.min.js` | 136.2 KB | `4081a14b` |
| `hazard` | `dist/engine/hazard.min.js` | 128.4 KB | `031de0de` |
| `eg` | `dist/engine/event-gate.min.js` | 40.5 KB | `9d168df8` |
| `panel` | `dist/engine/panel.min.js` | 337.1 KB | `aba48450` |

## 核心产物说明

| 文件 | 体积 | 说明 |
|---|---|---|
| `dist/core.min.js` | 43.9 KB | 入口路由与 lab 口令门禁 / 离线回退切换 |
| `dist/engine/runtime.min.js` | 350.5 KB | 运行时核心与 18 项常驻基座（含零 touchmove 滑动防误触与 ST-TT-Patch 避让） |
| `dist/theme/modal-css.min.js` | 54.5 KB | 象牙/黑曜双主题全胶囊按钮样式（CSS AST 压缩，零 backdrop-filter） |
| `dist/versions/v6.5.1.min.js` | 1502.2 KB | 正式版离线回退快照 |
| `dist/versions/v5.2.0.min.js` | 1239.5 KB | 正式版离线回退快照 |
