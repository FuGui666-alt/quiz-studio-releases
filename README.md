# Quiz Studio 发布页（Windows 桌面版 / Android）

本仓库只提供 Quiz Studio 编译好的安装包、更新清单与校验文件，不包含应用源码、题库源文件或作答数据。

## 最新版本

- 版本：**v0.13.1**（Windows 10/11 x64 + Android 7.0 及以上）
- 更新内容：
  - Windows 桌面版自动更新检测：优先读取本仓库 `update.json`，自动识别 `.exe`（优先 setup）/ `.msi` 安装包，不再把安卓 APK 当作桌面版更新包。
  - 更新弹窗与设置页显示 Windows 10/11（x64）说明、「下载 Windows 安装包」按钮、安装包大小与 SHA-256 校验值，并提示下载后先退出应用再覆盖安装。
  - 多线路下载：支持 gh-proxy 镜像 `raw.githubusercontent.com` / `github.com` 链接，更新检查加入 Raw `update.json` 与 GitHub API 兜底。
  - Windows 外链改由系统默认浏览器打开，避免在应用窗口内跳转覆盖当前页面。
  - 安卓端横屏适配：在 1280×720 等短横屏练习页中压缩题卡与操作栏间距，翻译 / 简答输入框与「查看参考译文 / 查看参考答案」按钮首屏完整可见，不再被底部操作栏遮挡。
  - 修复 Android 9 等旧 WebView 不支持 `Intl.Segmenter` 时中文关键词被切成「奥黛、是一、而富」等跨词碎片的问题，改为按标点、虚词与停用词切分，参考匹配度仍由本地计算。
  - 安卓 APK 同步支持分平台更新清单与 gh-proxy 镜像下载线路，启动后自动检查公开更新源并在发现新版本时弹窗询问，不强制更新。

## 下载

- [Releases 页面](https://github.com/FuGui666-alt/quiz-studio-releases/releases/latest)
- Android APK 直链（v0.13.1）：<https://github.com/FuGui666-alt/quiz-studio-releases/releases/download/v0.13.1/QuizStudio-v0.13.1.apk>
  - 大小：14,338,324 字节（约 13.7 MB）
  - SHA-256：`dd2e2ada5933982580617ab787abdcf8f13ead8b43a7de139fadc15c41ec5994`
  - 最低系统：Android 7.0（API 24）
- Windows 安装包直链：<https://github.com/FuGui666-alt/quiz-studio-releases/releases/download/v0.13.1/Quiz.Studio_0.13.1_x64-setup.exe>
  - 大小：9,158,365 字节（约 8.7 MB）
  - SHA-256：`c85a17ba1d8c78de3b50b03e6d94e57140338be70b8dba7572c3e30e82edb7c0`
  - MSI：`Quiz.Studio_0.13.1_x64_en-US.msi`（9,576,448 字节，SHA-256 `33beed1aa30416bea72ac6436df9c15f30e185053e01712bbe5ecdf0fbb3db47`）
- GitHub 打不开时：在链接前加上 `https://gh-proxy.com/`，或使用 App 更新弹窗里的「GitHub 加速镜像」线路。

## 安装与更新

### Android

1. 下载 `QuizStudio-v0.13.1.apk` 后点击安装；已安装 v0.13.0 及更早版本的用户可直接覆盖安装，本地题库与作答记录保留。
2. 首次安装需要在系统提示中允许「安装未知应用」。
3. 之后发布新版本时，应用启动约 1 秒会自动检查 `update.json`，发现新版会弹窗展示更新内容；当前版本已是最新时不弹窗。
4. 卸载或重装前，请先在「设置 → 数据与备份」导出 JSON 备份。

### Windows

1. 先退出正在运行的 Quiz Studio（任务栏或系统托盘确认没有残留进程）。
2. 双击 `Quiz.Studio_0.13.1_x64-setup.exe`，按提示完成安装；已有 v0.13.0 会直接覆盖升级，本地题库与作答记录保留。
3. 安装后启动应用，在「设置 → 检查更新」应显示「当前已是最新版本（v0.13.1）」。
4. 之后发布新版本时，应用启动约 1 秒自动检查 `update.json`，发现新版会弹窗展示更新内容；点击「下载 Windows 安装包」后由系统浏览器下载，再退出应用运行安装包即可。
5. 卸载或重装前，请先在「设置 → 数据与备份」导出 JSON 备份。

## 校验文件完整性

Android（PowerShell）：

```powershell
Get-FileHash ".\QuizStudio-v0.13.1.apk" -Algorithm SHA256
```

Windows（PowerShell）：

```powershell
Get-FileHash ".\Quiz.Studio_0.13.1_x64-setup.exe" -Algorithm SHA256
```

结果应与上方 SHA-256 完全一致（忽略大小写）。`android/SHA256SUMS-android.txt` 提供 APK 校验值，`windows/SHA256SUMS.txt` 提供 exe 与 msi 校验值。

## 自动更新清单

- 根目录 [`update.json`](update.json) 是 Windows 与 Android 共用的更新清单，包含版本号、更新说明和 `windows` / `android` 两个分平台对象（`url / name / size / sha256`）。
- 为兼容旧版安卓客户端，清单同时保留顶层 `apkUrl / url / apkName / size / sha256` 字段（指向 Android APK）；旧版弹窗依赖这些字段显示下载按钮。
- `main` 分支的原始文件地址：`https://raw.githubusercontent.com/FuGui666-alt/quiz-studio-releases/main/update.json`（App 会自动走 gh-proxy 镜像再回退直连）。
- 每次发布新版本时，将编译好的安装包分别放入 `windows/`、`android/`，更新 `update.json` 并推送到 `main`，`.github/workflows/release.yml` 会自动创建/更新 GitHub Release 并上传全部安装包、`update.json` 与校验文件。

## 旧版安卓 APK（遗留）

- v0.9.0 APK 仍保留在仓库根目录：`QuizStudio-v0.9.0.apk`（14,290,218 字节，SHA-256 `E8C68F168E67D5B60B11E1A34832B765D3A9DB0ABED78E42A8682E618161E3BA`），仅作历史版本留档，不作为当前更新推送。
- 新版本安装包分为 Windows（`.exe / .msi`）与 Android（`.apk`），请按设备平台下载对应安装包，不要混用。