# Quiz Studio APK 发布页与公共题库目录

本仓库仅提供 Quiz Studio 安卓安装包下载、公共题库目录与反馈入口，不包含应用源码；主源码仓库保持私有。

> **非官方声明**：Quiz Studio 是非皖西学院官方应用，属于学生个人课余作品，与皖西学院及各二级学院、任课教师均无隶属、合作或背书关系。无账号、无统计 SDK，题库与作答记录默认只保存在本机；详细隐私说明见 App「设置 → 关于与作者」。

## 最新版本

- 版本：v0.8.1（versionCode 8101，适用于 Android 7.0 及以上）
- 文件：`QuizStudio-v0.8.1.apk`
- 大小：约 13.6 MB（14,281,023 字节）
- SHA-256：`91BF3784A98B9826327F529A01DEE2AD9427AF2EF21FD3A6BB423B62A1BC3783`
- 更新内容：
  - 更新弹窗与设置页检查更新时直接展示本次更新内容；不强制更新，可稍后自行下载覆盖安装。
  - 首次启动新增非官方与隐私声明，并接入 4 步使用指引；可在设置页选择是否每次启动都显示使用指引。
  - 自建题库新增「分享题库」：可直接生成分享包发给朋友，也可在审核前提交到公共题库。
  - 导入支持 `quiz-studio-shared-bank` 分享包，并保留学院、时间、来源类型与适用范围。

## 下载

- [前往 Releases 页面下载最新 APK](../../releases/latest)
- 直链：<https://github.com/FuGui666-alt/quiz-studio-releases/releases/download/v0.8.1/QuizStudio-v0.8.1.apk>
- GitHub 打不开时：使用 App 更新弹窗里的备用下载线路，或在浏览器打开 `https://gh-proxy.com/` 加上面的直链地址。

## 更新说明

- 新版本发布后，App 启动检查更新或在「设置 → 检查更新」发现新版本时会弹出更新确认框，直接展示 `update.json` 中的 `notes` 更新内容，用户可以选择「立即更新」或「暂不更新」，不会强制拦截旧版本。
- 发布新版本时，修改 `.github/workflows/release.yml` 中的 `VERSION`、`ASSET`、`TAG`、`release-notes.md` 和 `notes` 更新内容，再推送新的 APK 即可自动生成 `update.json` 并发布 Release。

## 公共题库与反馈

- 公共题库目录：`shared-banks/index.json`，当前为空；上架规则见 `shared-banks/README.md`。
- 题库分享提交：可在 App 保存时选择「分享给大家」，用「邮件发送给作者」把 JSON 分享包发到 `1239429138@qq.com`，或到 [Issues](https://github.com/FuGui666-alt/quiz-studio-releases/issues) 提交。**提交后不会自动公开，需作者审核通过后才会加入公共题库。**
- 题目纠错：在刷题页点「题目有误？点此纠错」，复制或邮件发送，自动带题库名、分节、题号与当前版本号。
- 意见反馈：可在 App 内直接提交 GitHub Issue，或发送邮件至 `1239429138@qq.com`。

## 安装与更新说明

1. 在安卓手机上打开下载链接，下载 APK 文件（适用于 Android 7.0 及以上）。
2. 在文件管理器中点击 APK，按提示允许“安装未知来源应用”。
3. 装过旧版可直接覆盖安装，本地题库与作答记录会保留；启动时若开启自动检查更新，发现新版本会弹窗展示更新内容并询问是否更新，也可以稍后在设置页手动检查更新。
4. 卸载、清除应用数据或换机前，请先在 App「设置 → 数据与备份 → 导出备份」保存 JSON 备份（离线 OCR 模型不包含在备份中）。

## 校验文件完整性

下载后可在电脑上校验 SHA-256，确认文件与发布版本一致：

```powershell
Get-FileHash .\QuizStudio-v0.8.1.apk -Algorithm SHA256
```

结果应与上方的 SHA-256 完全一致。