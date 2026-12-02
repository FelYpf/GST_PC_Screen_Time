# GST — 全局软件计时器

> 安静地记录每个软件的使用时长，再用一块像素墨水屏，把今天的数字摆在你面前。

GST（Global Software Timer）是一个 Windows 桌面计时器：常驻后台，每 5 秒采样，自动识别正在运行的软件；不需要手动开始，不需要账号，默认只在检查更新时联网。这个工作区包含完整的高保真前端、可运行的浏览器预览，以及 **已经编译、已经启动验证过** 的 Tauri v2 + Rust 原生应用。

<img width="1440" height="900" alt="achievements" src="https://github.com/user-attachments/assets/c5562006-d7d6-44f2-b5e9-1c6200e3440d" />
## 交付状态（2026-12-02 更新）

| 部分 | 状态 |
| --- | --- |
| Web 前端 / 桌面 UI | **已完成并验证**：6 个页面、主题、日历、统计、成就、设置、CSV、PNG 海报、快捷键都能运行 |
| 浏览器预览 | **可直接运行**：`index.html` 不需要构建、不需要服务器、不联网；预览使用内置示例数据 |
| Tauri v2 原生后端 | **已编译、已启动、已实测**：SQLite schema v2、Win32 采样、托盘、自启动、备份 / 恢复、更新检查都在真实进程中跑通 |
| 原生数据与 UI 的桥接 | **已完成**：`gst_snapshot` + `gst:tick` + 原生图标 + 原生设置 + 关闭询问 + 导出对话框 |
| 原生安装包 | **已生成**：NSIS（currentUser）与 MSI，见 `release/` 和 `src-tauri/target/release/bundle/` |
| 字体 | **已打包**：Inter（拉丁）+ Noto Sans SC（思源黑体同源），完全离线，不再依赖系统字体 |
| Windows 主题色 | **已接入**：`gst_system_accent` 读取 DWM 强调色，实测返回 `#4191a1` |
| 大字号窗口 | **已修复**：`textSize=large` 时原生窗口最小尺寸动态改为 1280×800 |
| 24 小时表盘 | **有真实数据源**：schema v2 新增 `hourly_totals`，按本地小时累计 recorded / active |

### 这次修掉了 README 原来列出的限制

| 原限制 | 现在的状态 |
| --- | --- |
| 1. 没有 EXE，原生后端未编译 | 已用 Rust 1.100.1（`x86_64-pc-windows-gnu`）+ winlibs MinGW 编译；生成 `.exe`、NSIS、MSI，并在本机启动验证 |
| 2. 前端预览用示例数据，桥接未完成 | 原生启动时先取 `gst_snapshot()`，之后监听 `gst:tick`；今日数据用 `live.todayApps` 覆盖持久化行；示例数据只在浏览器预览里保留 |
| 3. 没有打包字体 | `assets/fonts/` 内置 InterVariable 与 101 个 Noto Sans SC unicode-range 分片，`fonts.css` 本地引用，CSP 不需要放宽 |
| 4. 跟随 Windows 主题色回退为蓝 | 新增 `gst_system_accent` 命令，前端把返回色写入 `--accent` / `--accent-2` / `--accent-ink` |
| 5. 更新检查是演示流程 | 原生端真的调用 `gst_check_update`：未配置地址会明确报错，配置后发起一次 HTTP 请求；仍不自动下载 / 不签名 |
| 6. 托盘 / UWP 归因的 Windows 限制 | 属于系统限制，保留“尽力而为 + 文档说明”；后台判定与诊断探测已实测可用 |
| 7. 大字号没有原生窗口下限 | `apply_text_scale()` 在启动与设置变更时调整最小尺寸，1280×800 / 1200×760 随 `textSize` 切换 |

### 原生运行实拍（真实数据，不是示例）
<img width="1440" height="900" alt="overview-dark" src="https://github.com/user-attachments/assets/f1a2fed2-ad8d-43bd-bcdb-dcb5bd5ff90c" />

<img width="1454" height="882" alt="native-running" src="https://github.com/user-attachments/assets/d266fc59-f47e-4402-b37f-eb102315a920" />

上图来自本机 `release/GST.exe` 的实际窗口：0.01 小时、04:31–04:33 的记录跨度、1 个窗口 / 3 个后台程序、原生图标与真实数据库读数。

## 快速预览（浏览器）

1. 双击根目录的 `index.html`，或双击 `start-preview.cmd`。
2. 推荐 Chrome / Edge，窗口 1440 × 900 或更大。
3. 预览完全离线；设置、特别关注、隐藏名单保存在浏览器 `localStorage`。

> 浏览器预览展示的是内置 366 天示例数据（跟随系统日期滚动），不是你电脑上的真实统计。要看真实数据请运行原生应用。

## 运行原生应用

安装包在 `release/`：

- `GST_1.0.0_x64-setup.exe` — NSIS，按当前用户安装，不需要管理员权限（8.1 MiB）
- `GST_1.0.0_x64_en-US.msi` — 企业分发用的 MSI（9.2 MiB）

也可以直接运行 `release/GST.exe`（便携版，首次启动会在 `%APPDATA%\com.gst.timer\` 建立数据库）。便携版必须和同目录的 `WebView2Loader.dll` 一起保留，否则 Windows 会报 `0xC0000135`（找不到 DLL）。首次启动需要 WebView2 Runtime；安装包使用静默下载引导，便携版要求系统已有 WebView2（Windows 11 默认自带）。`release/SHA256SUMS.txt` 是四个文件的校验和。

数据位置：

```
%APPDATA%\com.gst.timer\gst.db      SQLite 数据库
%APPDATA%\com.gst.timer\gst.log     本机日志
%APPDATA%\com.gst.timer\backups\    备份目录
```

WebView2 的浏览器缓存默认在 `%LOCALAPPDATA%\com.gst.timer`；如果该目录被组策略 / 受限令牌拒绝，GST 会自动回退到 `%APPDATA%\com.gst.timer\WebView2`，并在日志里记录原因。

> 安装包和 EXE 未做代码签名，Windows SmartScreen 可能提示“未知发布者”。首次运行前可以对照 `release/SHA256SUMS.txt` 核对文件哈希。

## 界面一览

| 软件 |
<img width="1440" height="900" alt="apps" src="https://github.com/user-attachments/assets/58d8421b-112d-4591-947f-3d283b4c0118" />

| 后台 |
<img width="1440" height="900" alt="background" src="https://github.com/user-attachments/assets/cc35d261-e4c1-428f-8df5-b87412d9f56b" />

| 统计 |
<img width="1440" height="900" alt="stats" src="https://github.com/user-attachments/assets/719156a1-f9cb-4a88-805c-bd70481634b2" />

| 成就 |
<img width="1440" height="900" alt="achievements" src="https://github.com/user-attachments/assets/590d4c17-b4f4-421c-914b-d33fe3c8e9fd" />

| 设置 |
<img width="1440" height="900" alt="settings" src="https://github.com/user-attachments/assets/a5d3d788-d0c7-4356-90ad-12c3a6af5296" />

| 外观 |
<img width="1440" height="900" alt="settings-appearance" src="https://github.com/user-attachments/assets/f4d4b289-fc8d-4ae7-9e7c-b55d9a30bfc3" />

| 日历 |
<img width="1440" height="900" alt="calendar" src="https://github.com/user-attachments/assets/8f177230-3b3a-4fcf-aefd-09aa7fe6a88e" />

| 关闭询问 |
<img width="1440" height="900" alt="dialog-close" src="https://github.com/user-attachments/assets/262230ca-87f6-4639-8911-ba7416e125e8" />

| 日报海报 |
<img width="1440" height="900" alt="dialog-daily-poster" src="https://github.com/user-attachments/assets/a4325178-d7c3-4354-9add-16646b4118a5" />

| 成就海报 |
<img width="1440" height="900" alt="dialog-achievement" src="https://github.com/user-attachments/assets/fd808998-7d41-4bc5-bdb8-7200083caf65" />

## 已实现的界面能力

- **概览**：云母玻璃外壳、像素字墨水屏读数窗、24 小时分段表盘、今日活跃进度、最常用、今日分布、正在运行、专注排行；历史日切换为「当日记录 / 当日活跃」「当日分布」，收起实时运行区。
- **软件**：特别关注卡片（今日 / 累计窗口、后台、专注、上一周对比、上次打开）、隐藏软件、已发现软件表格；离线中文 / 英文 / 拼音全拼 / 首字母搜索（原生端用内置 `pinyin-pro` 现算）；原生应用图标。
- **后台**：墨水屏后台概况条、实时 CPU / 内存 / 进程与 CPU 时间、历史峰值视图、自动忽略列表、口径说明。
- **统计**：近 7 天 / 本周 / 本月 / 近 30 天 / 今年 / 自定义（最长 366 天）的“走纸记录仪”折线图与周标记；作息、区间排行、开着没用、会话与上一等长区间对比；区间汇总表。
- **成就**：90 天 / 半年 / 一年点阵热力图、当前 / 最长连续、个人纪录、10–1000 小时及 6666 小时里程碑、近 30 天软件来去；成就海报对话框（方向键、输入跳转、回车 / 双击保存）。
- **设置**：本机状态、运行、显示、外观、数据、隐私六组；配置即时保存并生效；启动页、周起始、主题、主题色、墨水屏配色支持键盘方向键选择；数据库大小 / 路径 / 版本来自真实快照。
- **通用**：浅色 / 深色 / 跟随系统；8 种主题色（含真实 Windows 强调色）；5 套墨水屏配色；125% 大字号；动画速度与减少动画；侧栏收起与 1200 宽自动收起；玻璃弹窗、日历、提示、右键式菜单；CSV（带 BOM）与 1080 × 1440 PNG 海报。
- **导出**：概览日报（海报 / CSV）、软件清单、后台记录、统计区间汇总 / 每日明细、成就海报；原生端通过系统保存对话框写入。
- **原生集成**：单实例、托盘菜单、关闭询问 / 最小化到托盘 / 退出、开机自启、备份 / 恢复 SQLite、设置导入导出、更新检查。
- **数据隐私**：前端没有网络请求；不读取窗口标题、文档名或网页标题；所有真实数据在本机 SQLite 中。

## 目录结构

```
.
├─ index.html                 静态应用入口（浏览器可直接打开）
├─ assets/
│  ├─ css/                    base / components / e-ink / pages / fonts
│  ├─ fonts/                  InterVariable + Noto Sans SC 分片
│  └─ js/
│     ├─ icons.js             内联 SVG 图标
│     ├─ util.js              工具函数
│     ├─ pinyin-pro.js        离线拼音（搜索用）
│     ├─ data.js              示例数据、原生快照 / tick 适配、统计与成就计算
│     ├─ state.js             设置、主题、Windows 强调色、路由状态
│     ├─ ui.js                像素字、菜单、模态、Toast、分段控件
│     ├─ charts.js            24 小时表盘、走纸记录仪、热力图
│     ├─ calendar.js          单日 / 区间日历
│     ├─ posters.js           本机 Canvas 海报
│     ├─ app.js               应用外壳、页面路由、快捷键、原生桥接
│     └─ pages/               六个页面模块
├─ dist/                      供 Tauri frontendDist 使用的静态副本
├─ src-tauri/                 Tauri v2 + Rust 原生后端（已编译）
├─ release/                   便携 EXE 与 NSIS / MSI 安装包副本
├─ docs/
│  ├─ backend.md              后端架构、SQLite v2、IPC 契约、构建与验证记录
│  └─ screenshots/            README 截图与全尺寸海报
├─ scripts/sync-dist.ps1      重新生成 dist/
└─ start-preview.cmd          打开本地预览
```

## 构建原生应用

本机实际使用的工具链（没有管理员权限、没有 MSVC）：

- Windows 11 x64、WebView2 Runtime 158+
- Rust 1.100.1，`x86_64-pc-windows-gnu`
- winlibs MinGW-w64 GCC 16.2.0（链接器）
- Node.js + pnpm + `@tauri-apps/cli` 2.13（仅打包用）

```powershell
# 1. 把静态前端（含字体）同步到 dist/
powershell -ExecutionPolicy Bypass -File scripts/sync-dist.ps1

# 2. 编译前检查 / 测试
cd src-tauri
cargo check
cargo test

# 3. 生成 EXE 与安装包
cargo build --release
# 本机把 Tauri CLI 装在 .tools/ 下；普通机器也可以先 cargo install tauri-cli --version "^2" 再 cargo tauri build
node ..\.tools\tauri-cli\node_modules\@tauri-apps\cli\tauri.js build
```

产物：

- `src-tauri/target/release/gst.exe`（或 `GST.exe`）
- `src-tauri/target/release/bundle/nsis/*.exe`
- `src-tauri/target/release/bundle/msi/*.msi`

GNU 链接器会打印一条 `.rsrc merge failure: multiple non-default manifests` 警告：rustc 的默认 manifest 与 Tauri 的 Common Controls v6 manifest 都使用 resource id 1。生成的 PE 仍带 manifest，应用可正常运行；正式签名发布建议在有 MSVC Build Tools + Windows SDK 的机器上重建，可消除该警告。`docs/backend.md` 记录了完整的工具链与验证细节。

## 技术说明

- 前端是纯 HTML/CSS/JavaScript，无打包器、无 CDN、无远程字体；像素数字由 5 × 7 点阵 SVG 现场生成，图表与海报用 SVG / Canvas。
- 视觉使用两级令牌：云母玻璃外观令牌 + 独立的墨水屏纸 / 墨令牌，所以主题色和墨水屏配色互不污染。
- 原生启动顺序：`gst_snapshot()` → 主题 / 字体 / 设置 → 首屏渲染 → 监听 `gst:tick`；5 秒 tick 只更新今日数据，避免整页频繁重绘。
- 样例数据分析在 `data.js` 中完成：按日聚合、等长区间比较、排名涨跌、开着没用、会话、连续天数、里程碑与海报；原生数据使用同一套分析与渲染代码。
- SQLite schema v2：`apps`、`daily_totals`、`app_daily`、`hourly_totals`、`settings`、`meta`；每 15 秒或跨日 / 退出时事务性落盘。
- 浏览器预览不做网络请求；Rust 后端也只在显式调用 `gst_check_update` 时联网。

## 已知限制（剩余，全部为真实限制）

1. **托盘图标无法可靠映射到进程**：Windows 11 的托盘由 XAML island 渲染，GST 用“有进程、无任务栏窗口”判定后台运行；托盘探测只做诊断，不声称知道图标属于谁。
2. **UWP 焦点归因是尽力而为**：Windows 10 风格的 `ApplicationFrameHost.exe` 宿主会尝试解析子窗口 pid，异常宿主仍可能归因到宿主或丢失焦点时间。
3. **同 basename 的不同产品可能合并**：应用身份基于小写 exe basename（带版本目录的 Chrome 等会正确合并）；两个都叫 `app.exe` 的产品目前只能隐藏、不能拆分。
4. **受保护进程可能读不到路径 / 会话**：这类进程会被跳过，或只留下 basename；这是 Windows 权限限制。
5. **两次采样之间的窗口开关不可见**：采样间隔默认 5 秒（可设 2–60 秒），打开次数与最长会话的分辨率就是采样间隔。
6. **睡眠 / 休眠间隔不计入**：超过 3 个采样周期的间隔按挂起处理，避免把睡眠时间算进使用时长；代价是这段时间被少记。
7. **今日持久化行最多滞后一个 flush 周期**（默认 15 秒）：界面用 `live` 数据校正今日，历史日只能等落盘。
8. **更新检查需要自己配置 `updateCheckUrl`**：原生端是真实 HTTP 请求，但没有内置更新服务器、代码签名或自动下载；未配置时会明确报错。
9. **没有数据保留 / 清理、没有暂停记录、没有合并 / 拆分 / 删除应用**：只有 366 天快照窗口，历史会继续增长；关闭到托盘仍继续记录。
10. **`pinyin` 列仍为 NULL（后端不生成）**：原生 UI 用前端 `pinyin-pro` 实时计算拼音与首字母，后端排序 / 分组未实现。
11. **小时数据从 schema v2 开始**：旧版本记录只有每日总数，没有小时桶，24 小时表盘对旧日期为空；新数据会正常累积。
12. **图标提取是尽力而为**：受保护 exe 或无彩色图标时 `gst_get_icons` 返回 `null`，界面保留颜色块 / 首字母回退；多显示器只提取系统大图标尺寸。
13. **EXE / 安装包未签名**：SmartScreen 可能提示未知发布者；`release/SHA256SUMS.txt` 可用于核对。正式分发需要代码签名证书。

## 隐私

所有记录都在本机 SQLite。没有账号、没有遥测，也不读取窗口标题、文档名和网页标题。只有点「检查更新…」并同意后，才会发起一次网络请求（需要先配置更新地址）。海报和 CSV 在本机绘制 / 生成，只写到你选择的位置。

---

GST v1.0.0 · 只记录，不设目标。
