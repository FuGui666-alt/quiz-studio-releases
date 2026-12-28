# Quiz Studio 发布页（Windows 桌面版 / Android）

> 把散落的复习资料，变成一座随时能练的私人题库。

Quiz Studio 是一款本地优先、离线可用的开源学习工具：把 Word、Excel、PPT、PDF、图片与扫描件整理成可作答、可判分、可复习的交互题库。本仓库只提供 Quiz Studio 编译好的安装包、更新清单与校验文件，不包含应用源码、题库源文件或作答数据。

- 项目介绍：[PROJECT_INTRO.md](PROJECT_INTRO.md)
- 更新日志：[CHANGELOG.md](CHANGELOG.md)
- 反馈与建议：[GitHub Issues](https://github.com/FuGui666-alt/quiz-studio-releases/issues)

## 最新版本

- Windows 桌面版：**v0.17.0**（Windows 10/11 x64）
  - 更新内容：
    - 新增分节重命名：题库详情页、编辑题库页与导入预览页均可修改分节名称；保存前统一校验空名称、超过 60 个字符和忽略大小写的重名，重命名只改名称，保留分节 ID、题目、作答记录与复习进度。
    - 设置页新增 FSRS 目标记忆率：提供 0.85、0.90、0.95 三档，默认 0.90；数值越高下次复习间隔越短，固定间隔模式下该选项禁用，切换后只影响之后的新调度。
    - 统计页新增首次作答正确率与最近 30 天学习概览：首次正确率只统计每题第一次作答，旧版本没有首次记录的题目显示「—」不猜测补写；概览展示活跃天数、累计作答、当前连续与历史最长连续。
    - 界面升级为「海盐蓝 + 薄荷青」视觉体系：统一设计令牌、毛玻璃顶栏、Hero 渐变波纹、玻璃统计卡、题库卡左侧用途色条、分节编号徽章、练习与考试选项及反馈层次；同步适配深色模式、键盘焦点可见与 360px 窄屏。
    - 保留轻量主程序与组件中心：安装包约 9.0 MiB，不内置模型，本地深度解析与高精度公式组件仍按需下载或本地导入；升级前建议通过「设置 → 数据与备份」导出备份。
- Android：**v0.21.0**（Android 7.0 及以上）
  - 更新内容：
    - v0.21.0 新增「本地解析组件」：安装包只保留内置 PP-OCRv6 tiny 兜底；版面分析、增强文字识别、表格识别与公式识别均在「设置 → 本地解析组件」由用户按需下载，统一存放在应用外部目录 `models/`，不进入安装包和网页数据库，不会自动下载。
    - v0.21.0 组件中心展示每个组件的体积、作用、依赖与状态，提供轻量增强包（PP-Layout CDLA + PP-OCRv6 small，约 36.9 MB）与标准增强包（PP-DocLayout-M + PP-OCRv6 small + SLANet-plus + MFR-1.5，约 110.4 MB）一键组合，也支持单项安装；版面组件互斥，切换时提示先删除旧组件并重新计算下载体积。
    - v0.21.0 下载前检查 Wi-Fi、剩余空间与设备内存，超 100 MB 使用断点续传，安装前校验文件大小与 SHA-256，支持取消、验证文件、单独删除与一键清空全部组件；删除组件不影响题库、作答记录和设置。
    - v0.21.0 增强文字识别接入 PP-OCRv6 small：已安装标准文字组件时优先用外部模型检测文字框并识别，检测模型用完立即释放；未安装时继续用内置 tiny，不下载组件也能离线导入；大模型文件改用原生分块读取，避免 WebView 桥接内存不足。
    - v0.21.0 修复 AI 讲解把 Markdown 与 LaTeX 公式显示成乱码的问题：新增安全渲染器，行内与块级公式用 KaTeX 渲染，不支持的公式命令回退为可复制的 LaTeX 源码，模型输出 HTML 一律转义；提示词、UTF-8 响应解码与编码异常提示一并加固，AI 讲解开关开启后不再被旧状态覆盖关闭；修复本地公式模型 tokenizer 丢字符、长公式截断和坏 LaTeX 写入题库。
    - 高精度实验包暂未开放；版面与表格模型当前完成按需下载、校验与管理，实际布局重建与表格还原将在后续实测评估后接入。本次仅更新 Android 端，Windows 桌面版保持 v0.17.0；已在雷电模拟器完成组件下载、互斥替换、校验、增强与基础 OCR、AI 渲染和一键清空验收，全量 67 个测试文件 528 项通过。升级前建议先导出备份，原有题库与学习记录保留。

## 下载

- [Releases 页面](https://github.com/FuGui666-alt/quiz-studio-releases/releases)
- **Windows 桌面版 v0.17.0 安装包直链**：<https://github.com/FuGui666-alt/quiz-studio-releases/releases/download/win-v0.17.0/Quiz.Studio_0.17.0_x64-setup.exe?v=0.17.0>
  - GitHub 打不开时使用 gh-proxy 加速：<https://gh-proxy.com/https://github.com/FuGui666-alt/quiz-studio-releases/releases/download/win-v0.17.0/Quiz.Studio_0.17.0_x64-setup.exe?v=0.17.0>
  - 大小：9,440,433 字节（约 9.0 MiB，轻量主程序，不内置模型组件）
  - SHA-256：`141fa5273fa695fb8967df58ee78fdc84429e09976be4fd8ac34c862367c74fa`
  - 系统要求：Windows 10/11 x64
- Android APK 直链（v0.21.0）：<https://github.com/FuGui666-alt/quiz-studio-releases/releases/download/v0.21.0/QuizStudio-v0.21.0.apk>
  - 大小：18,946,270 字节（约 18.1 MiB，仅内置 PP-OCRv6 tiny 兜底，其他模型按需下载）
  - SHA-256：`5b931e20b850da8362e26b07a9a0e5a57222ee54c1f42ea067a634709db1eb6e`
  - 最低系统：Android 7.0（API 24），包内版本号 12100
- GitHub 打不开时：在 GitHub 链接前加上 `https://gh-proxy.com/`，或使用 App 更新弹窗里的「GitHub 加速镜像」线路。

## 安装与更新

### Android

1. 下载 `QuizStudio-v0.21.0.apk` 后点击安装；已安装 v0.20.0 及更早版本的用户可直接覆盖安装，本地题库与作答记录保留。
2. 首次安装需要在系统提示中允许「安装未知应用」。
3. 之后发布新版本时，应用启动约 1 秒会自动检查根目录 `update.json`，发现新版会弹窗展示更新内容；当前版本已是最新时不弹窗。
4. 不下载任何组件也能使用内置 PP-OCRv6 tiny 导入文字清楚的图片；需要多栏试卷、增强文字识别、表格或公式组件时，进入「设置 → 本地解析组件」在 Wi-Fi 下按需下载，组件保存在应用外部目录 `models/`，可单独删除或一键清空，删除组件不影响题库与记录。
5. 卸载或重装前，请先在「设置 → 数据与备份」导出 JSON 备份。

### Windows

1. 先退出正在运行的 Quiz Studio（任务栏或系统托盘确认没有残留进程）。
2. 双击 `Quiz.Studio_0.17.0_x64-setup.exe`，按提示完成安装；已有旧版本会直接覆盖升级，本地题库与作答记录保留。
3. 安装后启动应用，在「设置 → 检查更新」应显示「当前已是最新版本（v0.17.0）」。
4. 首次使用本地深度解析前，请进入「设置 → 本地解析组件 → 组件中心」按需安装组件：推荐标准套件约 954 MB，高精度公式增强包约 639.3 MB 下载 / 701 MB 占用；不安装也能使用内置快速解析。
5. 之后发布 Windows 新版本时，应用启动约 1 秒自动检查 `windows/update.json`；点击「下载 Windows 安装包」后由系统浏览器下载（优先 gh-proxy 镜像），再退出应用运行安装包即可，已安装的模型组件不会因此重新下载。
6. 卸载或重装前，请先在「设置 → 数据与备份」导出 JSON 备份；卸载时不要勾选清除应用数据，否则模型组件和本地记录可能被删除。

## 校验文件完整性

Android（PowerShell）：

```powershell
Get-FileHash ".\QuizStudio-v0.21.0.apk" -Algorithm SHA256
```

Windows（PowerShell）：

```powershell
Get-FileHash ".\Quiz.Studio_0.17.0_x64-setup.exe" -Algorithm SHA256
```

结果应与上方 SHA-256 完全一致（忽略大小写）。`android/SHA256SUMS-android.txt` 提供 APK 校验值，`windows/SHA256SUMS.txt` 提供 Windows v0.17.0 安装包校验值。

## 自动更新清单

- `windows/update.json`：Windows 桌面版独立更新清单，`platform` 为 `windows`，版本号 `0.17.0`、标签 `win-v0.17.0`，只面向桌面端；Windows 版 App 会优先读取它（`raw.githubusercontent.com` 与 gh-proxy 镜像多线路），不会误读安卓发布流程维护的根目录 `update.json`。
- 根目录 [`update.json`](update.json)：Android 与旧版客户端使用的更新清单，当前为 **v0.21.0**（安卓最新，`versionCode` 12100，2026-12-28 发布），保留顶层 `apkUrl / url / apkName / size / sha256` 字段兼容旧安卓弹窗；其中 `windows` 对象仍指向 Windows v0.17.0 安装包，避免旧版 Windows 客户端误把 APK 当作桌面更新包。
- Windows 专属版本使用 `win-vX.Y.Z` 标签以 **prerelease** 发布（例如 `win-v0.17.0`），不占用 `releases/latest`，因此不会让 Android 端通过 GitHub API 误报有新版；Android 专属版本使用 `vX.Y.Z` 标签以 latest 发布，只含 APK、安卓校验文件与 `update.json`。
- `main` 分支清单地址：
  - Windows：`https://raw.githubusercontent.com/FuGui666-alt/quiz-studio-releases/main/windows/update.json`
  - Android：`https://raw.githubusercontent.com/FuGui666-alt/quiz-studio-releases/main/update.json`
- 发布流程：
  - Windows 专属版本：先把更新后的 `windows/update.json` 与 `windows/SHA256SUMS.txt` 提交到 `main`；再把安装包作为 `part001.bin` 放入临时分支 `win-vX.Y.Z-part001`，推送临时分支 `windows-staging`（内容同 `main`）触发 `.github/workflows/publish-windows-staging.yml`。工作流会拉取分卷、合并校验、创建 `win-vX.Y.Z` prerelease 并上传安装包、`SHA256SUMS.txt` 与 `update.json`，成功后自动删除 `windows-staging` 与全部分卷分支。
  - 双平台合并版本：将安装包分别放入 `windows/`、`android/`，更新根目录 `update.json` 并推送到 `main`，`.github/workflows/release.yml` 会创建/更新 latest Release。
  - Android 专属版本：将 APK 放入 `android/`、更新 `android/SHA256SUMS-android.txt` 与根目录 `update.json`（`tag` 使用 `vX.Y.Z`），推送到 `main` 后 `.github/workflows/publish-android.yml` 会校验 APK 并创建/更新 latest Release，只上传 Android 资产。

## 旧版安卓 APK（遗留）

- v0.9.0 APK 仍保留在仓库根目录：`QuizStudio-v0.9.0.apk`（14,290,218 字节，SHA-256 `E8C68F168E67D5B60B11E1A34832B765D3A9DB0ABED78E42A8682E618161E3BA`），仅作历史版本留档，不作为当前更新推送。
- 新版本安装包分为 Windows（`.exe / .msi`）与 Android（`.apk`），请按设备平台下载对应安装包，不要混用。
