# HULA Studio 0.14.0

## Windows x64 安装与手册

[下载 18 页中文图解手册](https://github.com/TWH393/HULA-Studio/releases/download/v0.14.0/G24-HULA-Studio-0.14-Field-Manual-CN.pdf) · [查看全部发行附件](https://github.com/TWH393/HULA-Studio/releases/tag/v0.14.0)

在 Windows 电脑上登录有权限的 GitHub 账号，将以下三个文件下载到同一个文件夹。请保留原文件名。

| 文件 | 用途 |
| --- | --- |
| [HULA-Studio-0.14.0-Setup-x64.part1](https://github.com/TWH393/HULA-Studio/releases/download/v0.14.0/HULA-Studio-0.14.0-Setup-x64.part1) | 安装包第一部分 |
| [HULA-Studio-0.14.0-Setup-x64.part2](https://github.com/TWH393/HULA-Studio/releases/download/v0.14.0/HULA-Studio-0.14.0-Setup-x64.part2) | 安装包第二部分 |
| [Join-HULA-Setup.cmd](https://github.com/TWH393/HULA-Studio/releases/download/v0.14.0/Join-HULA-Setup.cmd) | 本地合并并验证安装包 |

1. 下载完成后，确保文件夹所在磁盘另有至少 2.4 GB 可用空间用于合并。
2. 双击 `Join-HULA-Setup.cmd`，看到 `SHA-256 OK` 后，在同一文件夹找到 `HULA-Studio-0.14.0-Setup-x64.exe`。
3. 双击生成的 EXE 安装。合并脚本仅在本地拼接文件和核对校验值，不会自动安装。安装包未作数字签名。

若浏览器阻止脚本下载，可在文件夹地址栏输入 `cmd`，按回车后逐行执行以下命令。请使用空的目标文件名，核对输出的 SHA-256 与下方完全一致后再安装。

```bat
copy /b "HULA-Studio-0.14.0-Setup-x64.part1"+"HULA-Studio-0.14.0-Setup-x64.part2" "HULA-Studio-0.14.0-Setup-x64.exe"
certutil -hashfile "HULA-Studio-0.14.0-Setup-x64.exe" SHA256
```

原始 EXE 的 SHA-256

```text
3616c4d8ac2d881aa45d67dd0cbd4890a99e9538974b703adba5377738b1a297
```

## 使用范围

本仓库保存 G24 的 Windows 安装程序和现场测试手册。下载完成后可以离线安装。手册中的飞行状态和读数为演示数据，真实设备仍需在获准场地由操作员监督验证。现场测试先看第 5 页，飞行前请先阅读第 16 页的应急操作。
