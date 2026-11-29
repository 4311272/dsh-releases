# 解决电脑大师 3.4.90

> **旧版已停止服务，请更新到本版。**（启动时会自动提示更新）

## 下载

| 版本 | 说明 |
|---|---|
| [ASA-DSH-3.4.90-setup.exe](https://github.com/4311272/dsh-releases/releases/download/v3.4.90/ASA-DSH-3.4.90-setup.exe) | **安装版（推荐）** |

下载慢？走中转加速：
<https://dsh-update-bridge.jjdiannaodashi.top/ghdl/4311272/dsh-releases/releases/download/v3.4.90/ASA-DSH-3.4.90-setup.exe>

## 安装说明（重要）

- **安装时自动检测并清理旧版本**，全自动，不需要手动卸载。
- **账号、对话记录、设置全部保留**，装完直接接着用，不用重新配置。
- 安装包校验值见下方「校验」，装前可自行比对。

## 本版更新（3.4.90）

- 撤销强制联网，改回 24 小时宽限，断网无感
- 修复启动时双窗口（3.4.87 引入的回归）
- 新增系统时间回拨检测
- 短链追踪与邮件文案可配置

## 校验

```
文件：ASA-DSH-3.4.90-setup.exe
大小：426,666,816 字节
SHA256：7d17d5d4b28781ae9ef3f6d3a761fded275a1277e957013c4349f84b66cc1d17
```

Windows 上核对：

```powershell
Get-FileHash .\ASA-DSH-3.4.90-setup.exe -Algorithm SHA256
```

## 常见问题

**装完打不开 / 提示文件被篡改**
安装过程中被杀软拦了文件，重跑安装包并允许即可；仍不行就在任务管理器结束所有「ASA DSH 3」进程后重装。

**提示版本过低**
本仓库只放正式版，测试版不对外。请用上面的链接下载最新版。
