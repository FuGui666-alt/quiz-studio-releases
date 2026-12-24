# Quiz Studio APK 发布页与公共题库目录

本仓库仅提供 Quiz Studio 安卓安装包下载、公共题库目录与反馈入口，不包含应用源码；主源码仓库保持私有。

## 最新版本

- 版本：v0.6.1
- 文件：`QuizStudio-v0.6.1.apk`
- 大小：约 13.5 MB
- SHA-256：`BBCB518FB95C29192271A6390B6042B439CF76179555148250F0F07D3B087C71`
- 更新内容：调整学院板块归类规则，按题库适用的学生学院归类；内置大学英语 3、中国近现代史纲要和 6 套大学物理全部归入电气与光电工程学院。保留意见反馈（邮箱 `1239429138@qq.com`）、公共题库分享（需作者审核）与启动更新弹窗。

## 下载

- [前往 Releases 页面下载最新 APK](../../releases/latest)
- 直链：<https://github.com/FuGui666-alt/quiz-studio-releases/releases/download/v0.6.1/QuizStudio-v0.6.1.apk>

## 公共题库与反馈

- 公共题库目录：`shared-banks/index.json`，当前为空；上架规则见 `shared-banks/README.md`。
- 题库分享提交：请到 [Issues](https://github.com/FuGui666-alt/quiz-studio-releases/issues) 选择「题库分享提交」模板并上传 App 导出的 JSON 分享文件。**提交后不会自动公开，需作者审核通过后才会加入公共题库。**
- 意见反馈：可在 App 内直接提交 GitHub Issue，或发送邮件至 `1239429138@qq.com`。

## 安装说明

1. 在安卓手机上打开下载链接，下载 APK 文件。
2. 在文件管理器中点击 APK，按提示允许“安装未知来源应用”。
3. 安装完成后打开 Quiz Studio；启动时会自动检查更新，发现新版本会弹窗询问是否更新。
4. 旧版本可直接覆盖安装 v0.6.1，原有本地题库与作答记录会保留。

## 校验文件完整性

下载后可在电脑上校验 SHA-256，确认文件与发布版本一致：

```powershell
Get-FileHash .\QuizStudio-v0.6.1.apk -Algorithm SHA256
```

结果应与上方的 SHA-256 完全一致。