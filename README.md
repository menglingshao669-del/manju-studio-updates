# ManjuStudio 更新包仓库（manju-studio-updates）

这个仓库**只放 ManjuStudio 的更新包**，不放源码工程、不放项目数据、
不放任何密钥/账号信息。ManjuStudio 0.1.6 起默认从这里自动检查更新：

- 清单地址：`https://raw.githubusercontent.com/menglingshao669-del/manju-studio-updates/main/update.json`

## 仓库里只有三个文件（放在仓库根目录、main 分支）

| 文件 | 是什么 |
|---|---|
| `update.json` | 更新清单：版本号、包体地址、`sha256`、`encoding`、更新说明 |
| `app.zip.b64` | app 目录 zip 的 base64 文本（客户端下载后解码成 zip，再按清单 `sha256` 校验解码后的 zip，校验不过不安装） |
| `README.md` | 本说明 |

当前版本：`0.1.8-pilot`。

## 首次发布（手动建仓后）

1. 在 GitHub 新建**公开**仓库 `manju-studio-updates`（默认分支 `main`）。
2. 把本目录的 `update.json`、`app.zip.b64`、`README.md` 三个文件
   上传到仓库根目录并提交。
3. 注意：0.1.6 本身需要先手动装一次（单 bat 安装包
   `ManjuStudio-0.1.6-Setup.zip`）；装好后软件启动时会在后台静默
   检查本仓库，有新版时窗口右上角按钮变琥珀色，点「一键更新」即可。
   检查失败（无网、仓库未建等）不弹窗打扰。

## 以后发新版

每次发版只更新这三个文件（覆盖同名文件提交即可）：

1. 重新生成 `app.zip.b64`（新版 app 目录 zip 的 base64 文本）。
2. 更新 `update.json`：`version` 改新版本号，`sha256` 改成
   **解码后 zip** 的 sha256，`encoding` 保持 `"base64"`，
   `url` 不变，`notes` 写这次改了什么。
3. `README.md` 里的当前版本号同步改一下（可选）。

客户端只认清单里的版本号和哈希：版本不比当前新就不会提示，
哈希对不上会直接丢弃不安装，旧版自动备份可回滚，项目数据不动。
