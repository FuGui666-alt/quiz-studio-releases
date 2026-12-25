# Quiz Studio 发布页（Windows 桌面版）

本仓库只提供 Quiz Studio 编译好的安装包、更新清单与校验文件，不包含应用源码、题库源文件或作答数据。

## 最新版本

- 版本：**v0.13.1**（Windows 10/11 x64）
- 安装包：`Quiz Studio_0.13.1_x64-setup.exe`
- 大小：9,158,365 字节（约 8.7 MB）
- SHA-256：`c85a17ba1d8c78de3b50b03e6d94e57140338be70b8dba7572c3e30e82edb7c0`
- MSI：`Quiz Studio_0.13.1_x64_en-US.msi`（9,576,448 字节，SHA-256 `33beed1aa30416bea72ac6436df9c15f30e185053e01712bbe5ecdf0fbb3db47`）
- 更新内容：
  - Windows 桌面版自动更新检测：优先读取本仓库 `update.json`，自动识别 `.exe`（优先 setup）/ `.msi` 安装包，不再把安卓 APK 当作桌面版更新包。
  - 更新弹窗与设置页显示 Windows 10/11（x64）说明、「下载 Windows 安装包」按钮、安装包大小与 SHA-256 校验值，并提示下载后先退出应用再覆盖安装。
  - 多线路下载：支持 gh-proxy 镜像 `raw.githubusercontent.com` / `github.com` 链接，更新检查加入 Raw `update.json` 与 GitHub API 兜底。
  - Windows 外链改由系统默认浏览器打开，避免在应用窗口内跳转覆盖当前页面。

## 下载

- [Releases 页面](https://github.com/FuGui666-alt/quiz-studio-releases/releases/latest)
- Windows 安装包直链：<https://github.com/FuGui666-alt/quiz-studio-releases/releases/download/v0.13.1/Quiz%20Studio_0.13.1_x64-setup.exe>
- GitHub 打不开时：在链接前加上 `https://gh-proxy.com/`，或使用 App 更新弹窗里的「GitHub 加速镜像」线路。

## 安装与更新

1. 先退出正在运行的 Quiz Studio（任务栏或系统托盘确认没有残留进程）。
2. 双击 `Quiz Studio_0.13.1_x64-setup.exe`，按提示完成安装；已有 v0.13.0 会直接覆盖升级，本地题库与作答记录保留。
3. 安装后启动应用，在「设置 → 检查更新」应显示「当前已是最新版本（v0.13.1）」。
4. 之后发布新版本时，应用启动约 1 秒自动检查 `update.json`，发现新版会弹窗展示更新内容；点击「下载 Windows 安装包」后由系统浏览器下载，再退出应用运行安装包即可。
5. 卸载或重装前，请先在「设置 → 数据与备份」导出 JSON 备份。

## 校验文件完整性

下载后可在 PowerShell 中校验 SHA-256：

```powershell
Get-FileHash ".\Quiz Studio_0.13.1_x64-setup.exe" -Algorithm SHA256
```

结果应与上方 SHA-256 完全一致（忽略大小写）。`windows/SHA256SUMS.txt` 同时提供 exe 与 msi 的校验值。

## 自动更新清单

- 根目录 [`update.json`](update.json) 是 Windows 桌面版优先读取的更新清单，包含版本号、更新说明和 `windows.url / name / size / sha256`。
- `main` 分支的原始文件地址：`https://raw.githubusercontent.com/FuGui666-alt/quiz-studio-releases/main/update.json`（App 会自动走 gh-proxy 镜像再回退直连）。
- 每次发布新版本时，将编译好的安装包放入 `windows/`、更新 `update.json` 并推送到 `main`，`.github/workflows/release.yml` 会自动创建/更新 GitHub Release 并上传安装包、`update.json` 与校验文件。

## 旧版安卓 APK（遗留）

- v0.9.0 APK 仍保留在仓库根目录：`QuizStudio-v0.9.0.apk`（14,290,218 字节，SHA-256 `E8C68F168E67D5B60B11E1A34832B765D3A9DB0ABED78E42A8682E618161E3BA`），仅作历史版本留档。
- 新版本安装包与更新已以 Windows 桌面版为主；安卓端请下载对应版本的 APK，不要使用 Windows `.exe` 安装包。