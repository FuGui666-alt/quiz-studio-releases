# Quiz Studio 发布页（Windows 桌面版 / Android）

本仓库只提供 Quiz Studio 编译好的安装包、更新清单与校验文件，不包含应用源码、题库源文件或作答数据。

## 最新版本

- Windows 桌面版：**v0.14.0**（Windows 10/11 x64）
  - 更新内容：
    - 新增「桌面深度解析（MinerU 4.5 本地引擎）」：安装包内置离线 Python 运行时与 Basic ONNX 模型，可识别扫描版 PDF、图片题库中的文字、LaTeX 公式、表格，并把 PDF 插图 / 电路图按原位置裁切保存；无需联网，安卓端保持轻量版不变。
    - 导入页新增深度解析开关（仅 Windows 桌面版显示）：默认使用内置快速解析，勾选后优先走本地 MinerU 引擎；未勾选时如果 PDF / 图片没有文字层或切不出题目，会自动尝试一次深度解析，失败仍可回退内置解析并给出原因。
    - 深度解析结果继续复用现有题目规则层与预览页，所有答案仍只来自原文明确写出的内容，找不到答案就显示「无答案」，不推断、不补写。
    - 解析规则改进：支持同一行里的 A. B. C. D. 选项与（ A ）答案拆分；支持教材式多级题号（如 9.3.6、10.3.11）切分独立题目；支持题干同一行直接跟「解：/答：」时把题干与答案分开。上述规则同时改善普通 PDF / 文本导入的识别效果。
    - Windows 自动更新改用独立的 `windows/update.json` 清单：Windows 专属版本只通知桌面端，不会让仍在使用 v0.13.1 的安卓端误报有新版；原根目录 `update.json` 继续服务安卓端。
- Android：**v0.16.0**（Android 7.0 及以上）
  - 更新内容：
    - 修复题库页「导出 JSON」只能拉起系统分享面板、没有本地保存入口的问题：拆分为「保存到本机」与「分享给朋友」；保存走 Android 系统文件保存器，默认文件名为 `QuizStudio-题库名.json`，分享写入专用缓存目录并在 60 秒后自动清理。
    - 离线公式识别新增「取消识别」：保留已识别结果与未处理公式原图；识别中显示已用时、当前进度与成功数，并逐题刷新结果对照区，完成后显示本次耗时与成功数。
    - 公式识别结果支持「全部 / 只看未识别、保留原图」筛选与「重试失败项」，失败项显示具体原因；识别过程中逐题把草稿保存到本机 IndexedDB，退出或重启应用后再次进入导入页会自动恢复上次进度。
    - 修复界面与文案：编辑题库分节题数按完形「空」数统计、二级页面顶栏固定可随时返回、随手记目标提示随选择动态更新、错题本已掌握归档空态提示修正。本次仅更新安卓端，未改动 Windows 电脑端。

## 下载

- [Releases 页面](https://github.com/FuGui666-alt/quiz-studio-releases/releases)
- **Windows 桌面版 v0.14.0 安装包直链**：<https://github.com/FuGui666-alt/quiz-studio-releases/releases/download/win-v0.14.0/Quiz.Studio_0.14.0_x64-setup.exe?v=0.14.0>
  - GitHub 打不开时使用 gh-proxy 加速：<https://gh-proxy.com/https://github.com/FuGui666-alt/quiz-studio-releases/releases/download/win-v0.14.0/Quiz.Studio_0.14.0_x64-setup.exe?v=0.14.0>
  - 大小：519,445,147 字节（约 495.4 MiB，安装包内置 MinerU 离线运行时与模型，因此比旧版大）
  - SHA-256：`fcc8f2b5db3621601cf78a07ab532e4c7277adcb4631ca0590b22482e9f36dce`
  - 系统要求：Windows 10/11 x64
- Android APK 直链（v0.16.0）：<https://github.com/FuGui666-alt/quiz-studio-releases/releases/download/v0.16.0/QuizStudio-v0.16.0.apk>
  - 大小：18,493,185 字节（约 17.6 MB，内置约 4.5 MB 本机离线 OCR 模型）
  - SHA-256：`3ca2e9f4f89ae67e452c198409fe0890b956d6623d44bf67d274e5a318a85c81`
  - 最低系统：Android 7.0（API 24）
- GitHub 打不开时：在 GitHub 链接前加上 `https://gh-proxy.com/`，或使用 App 更新弹窗里的「GitHub 加速镜像」线路。

## 安装与更新

### Android

1. 下载 `QuizStudio-v0.16.0.apk` 后点击安装；已安装 v0.15.2 及更早版本的用户可直接覆盖安装，本地题库与作答记录保留。
2. 首次安装需要在系统提示中允许「安装未知应用」。
3. 之后发布新版本时，应用启动约 1 秒会自动检查根目录 `update.json`，发现新版会弹窗展示更新内容；当前版本已是最新时不弹窗。
4. 卸载或重装前，请先在「设置 → 数据与备份」导出 JSON 备份。

### Windows

1. 先退出正在运行的 Quiz Studio（任务栏或系统托盘确认没有残留进程）。
2. 双击 `Quiz.Studio_0.14.0_x64-setup.exe`，按提示完成安装；已有旧版本会直接覆盖升级，本地题库与作答记录保留。
3. 安装后启动应用，在「设置 → 检查更新」应显示「当前已是最新版本（v0.14.0）」。
4. 之后发布 Windows 新版本时，应用启动约 1 秒自动检查 `windows/update.json`；点击「下载 Windows 安装包」后由系统浏览器下载（优先 gh-proxy 镜像），再退出应用运行安装包即可。
5. 首次使用「桌面深度解析」处理多页扫描 PDF 时会比快速解析慢（单页约数秒），结果会缓存到当前导入预览；解析失败会自动回退内置解析并显示原因。
6. 卸载或重装前，请先在「设置 → 数据与备份」导出 JSON 备份。

## 校验文件完整性

Android（PowerShell）：

```powershell
Get-FileHash ".\QuizStudio-v0.16.0.apk" -Algorithm SHA256
```

Windows（PowerShell）：

```powershell
Get-FileHash ".\Quiz.Studio_0.14.0_x64-setup.exe" -Algorithm SHA256
```

结果应与上方 SHA-256 完全一致（忽略大小写）。`android/SHA256SUMS-android.txt` 提供 APK 校验值，`windows/SHA256SUMS.txt` 提供 Windows v0.14.0 安装包校验值。

## 自动更新清单

- `windows/update.json`：Windows 桌面版独立更新清单，`platform` 为 `windows`，版本号与下载地址只面向桌面端；Windows 版 App 会优先读取它（`raw.githubusercontent.com` 与 gh-proxy 镜像多线路），全部失败时才回退根目录 `update.json`。
- 根目录 [`update.json`](update.json)：Android 与旧版客户端使用的更新清单，当前为 **v0.16.0**，保留顶层 `apkUrl / url / apkName / size / sha256` 字段兼容旧安卓弹窗；其中 `windows` 对象指向 Windows v0.14.0 安装包，避免旧版 Windows 客户端误把 APK 当作桌面更新包。
- Windows 专属版本使用 `win-vX.Y.Z` 标签以 **prerelease** 发布（例如 `win-v0.14.0`），不占用 `releases/latest`，因此不会让 Android 端通过 GitHub API 误报有新版；Android 专属版本使用 `vX.Y.Z` 标签以 latest 发布，只含 APK、安卓校验文件与 `update.json`。
- `main` 分支清单地址：
  - Windows：`https://raw.githubusercontent.com/FuGui666-alt/quiz-studio-releases/main/windows/update.json`
  - Android：`https://raw.githubusercontent.com/FuGui666-alt/quiz-studio-releases/main/update.json`
- 发布流程：
  - Windows 专属版本：将安装包分卷放入临时分支 `windows-staging` 的 `staging/parts/`，同分支带上 `windows/update.json` 与 `windows/SHA256SUMS.txt`，推送后 `.github/workflows/publish-windows-staging.yml` 会自动合并、校验 SHA-256、创建 prerelease 并清理临时分支。
  - 双平台合并版本：将安装包分别放入 `windows/`、`android/`，更新根目录 `update.json` 并推送到 `main`，`.github/workflows/release.yml` 会创建/更新 latest Release。
  - Android 专属版本：将 APK 放入 `android/`、更新 `android/SHA256SUMS-android.txt` 与根目录 `update.json`（`tag` 使用 `vX.Y.Z`），推送到 `main` 后 `.github/workflows/publish-android.yml` 会校验 APK 并创建/更新 latest Release，只上传 Android 资产。

## 旧版安卓 APK（遗留）

- v0.9.0 APK 仍保留在仓库根目录：`QuizStudio-v0.9.0.apk`（14,290,218 字节，SHA-256 `E8C68F168E67D5B60B11E1A34832B765D3A9DB0ABED78E42A8682E618161E3BA`），仅作历史版本留档，不作为当前更新推送。
- 新版本安装包分为 Windows（`.exe / .msi`）与 Android（`.apk`），请按设备平台下载对应安装包，不要混用。