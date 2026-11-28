# 客户端整包、安装与更新

本文记录 90UD 客户端包的结构、安装位置、校验方法和登录器更新流程。包处理经验来自 90JP，但 90UD 的更新协议、PVF 格式和目录布局不同，不能直接套 90JP 的脚本。

## 1. 当前测试包

| 项目 | 值 |
|---|---|
| 原始文件 | `D:\BaiduNetdiskDownload\客户端.zip` |
| 压缩大小 | `16,460,979,526` 字节（约 15.3 GiB） |
| SHA-256 | `189c61b7b77b5f7a714c3e2f4bab04306b6bc98e11c3a79097c9679427f78e8a` |
| ZIP 条目 | 8,666（8,495 个文件 + 171 个目录） |
| 顶层目录 | `客户端/` |
| 解压后 | `20,440,471,808` 字节（约 19.0 GiB） |

关键文件：

| 文件 | 大小 | 说明 |
|---|---:|---|
| `DFO.exe` | 87,183,360 | 游戏客户端 |
| `Script.pvf` | 108,547,994 | 客户端/服务端共用的运行时 PVF |
| `90US 自建登录器.exe` | 148,870,495 | 单文件登录器 |
| `us_extend_dll/usdof_cn_fix.dll` | 200,704 | 客户端补丁目录中的现有 DLL |
| `version.ini` | 4,672 | 客户端版本信息 |
| `package.lst` / `localpackage.lst` | 658,395 | 资源包索引 |

当前解压出的 `Script.pvf` SHA-256：

```text
75610d4a9207cd967330168a032249baa67ae630a5658982657f142cb16a988c
```

该值应与服务端当前发布记录的 `file_sha256` 一致。换包或改 PVF 后，以实际发布记录为准，不要盲信本文档里的旧哈希。

> 这是当前测试包的哈希。重新从百度网盘下载或换包后，以实际 `Get-FileHash` 结果为准，不要盲信文档里的旧值。

## 2. 磁盘与路径

- 压缩包 15.3GiB + 解压后 19.0GiB + 更新备份/临时目录，建议至少 **60GB** 空闲。
- 目标盘必须是 NTFS；不要放在 FAT32/exFAT 移动盘上。
- 路径尽量短、尽量 ASCII。`D:\Games\90UD\USDOF` 比多层中文目录稳。
- 不要用 Windows 资源管理器直接解压 15GB 包；它慢且容易在长路径/中文名上出错。

## 3. 校验

PowerShell：

```powershell
$zip = 'D:\BaiduNetdiskDownload\客户端.zip'
(Get-Item $zip).Length
(Get-FileHash $zip -Algorithm SHA256).Hash.ToLower()
```

期望：

```text
16460979526
189c61b7b77b5f7a714c3e2f4bab04306b6bc98e11c3a79097c9679427f78e8a
```

Linux（如果包在共享盘）：

```bash
stat -c '%s' 客户端.zip
sha256sum 客户端.zip
```

校验不通过时不要解压：重新下载或换源。不要用“能解压”代替哈希校验。

## 4. 解压与放置

90UD 的默认布局是客户端 `USDOF/` 与服务端 `server_proto/` 同级：

```text
D:\Games\90UD\
├── server_proto\
├── player_launcher\
├── gm_manager\
├── party_relay\
└── USDOF\                 # 客户端根目录
    ├── DFO.exe
    ├── Script.pvf
    ├── 90US 自建登录器.exe
    ├── us_extend_dll\
    ├── ImagePacks2\
    ├── AudioPacks\
    └── ...
```

ZIP 的顶层是 `客户端/`，所以有两种做法：

1. 解压到临时目录，再把 `客户端\*` 移动到 `D:\Games\90UD\USDOF\`。
2. 直接解压到 `D:\Games\90UD`，然后把生成的 `客户端` 目录改名为 `USDOF`。

7-Zip：

```powershell
& 'C:\Program Files\7-Zip\7z.exe' x 'D:\BaiduNetdiskDownload\客户端.zip' -o'D:\Games\90UD\_client_tmp' -y
Move-Item 'D:\Games\90UD\_client_tmp\客户端\*' 'D:\Games\90UD\USDOF\' -Force
```

Windows 自带 `tar.exe`：

```powershell
New-Item -ItemType Directory -Force 'D:\Games\90UD\USDOF' | Out-Null
tar.exe -xf 'D:\BaiduNetdiskDownload\客户端.zip' -C 'D:\Games\90UD\_client_tmp'
```

解压后确认：

```powershell
Test-Path 'D:\Games\90UD\USDOF\DFO.exe'
Test-Path 'D:\Games\90UD\USDOF\Script.pvf'
(Get-FileHash 'D:\Games\90UD\USDOF\Script.pvf' -Algorithm SHA256).Hash.ToLower()
```

`Script.pvf` 的 SHA-256 应该等于服务端当前发布记录的 `file_sha256`。如果服务端用 `USDOF_PVF_PATH` 指向别处，以那个文件为准。

## 5. 服务端 PVF 路径

默认：

```text
<repo>/USDOF/Script.pvf
```

即 `server_proto` 的同级客户端目录。需要覆盖时：

```powershell
$env:USDOF_PVF_PATH = 'D:\Games\90UD\USDOF\Script.pvf'
python .\server_proto\start.py --host 127.0.0.1 --control-host 127.0.0.1 --login-host 127.0.0.1
```

也可以设置 `USDOF_CLIENT_DIR` 改客户端目录。不要同时维护两份长期使用的 `Script.pvf`；否则服务端和客户端会各读各的，出现“服务端正常、客户端没变化”。

## 6. 登录器放哪里

`90US 自建登录器.exe` 必须放在客户端根目录，和 `DFO.exe`、`Script.pvf` 同级。登录器启动时会检查：

- `DFO.exe` 存在；
- `Script.pvf` 存在；
- 客户端目录没有重解析链接（junction/symlink）绕过更新保护。

登录器还会维护/读取：

```text
launcher.json
server-cert.pem
密钥与校验.json
```

这些文件属于实例连接配置，更新包不允许覆盖。不要把管理令牌、证书私钥或玩家数据库提交到仓库。

## 7. 更新流程

90UD 的更新由登录器完成，不走 90JP 的 `Update-Client.ps1`。

### 7.1 整包更新

1. 登录器从 GM/登录服务读取当前 PVF 发布记录。
2. 客户端不完整时使用 `client_download_url`；客户端已存在但需要更新时优先 `download_url`。
3. 下载更新包，限制 32GB；解压限制 64GB。
4. 校验签名清单（`PythonUpdateTrust`）和包内 `Script.pvf` 的 SHA-256。
5. 退出 `DFO.exe`，事务式备份/替换文件。
6. 安装后再次校验 `Script.pvf`，失败则回滚。
7. 保留 `launcher.json`、`server-cert.pem`、`密钥与校验.json`，不覆盖登录器自身。

### 7.2 DLL 补丁

`client_patches` 只允许：

```text
us_extend_dll/<name>.dll
```

约束：

- 单文件 256B ~ 768KB；
- 最多 50 个；
- 文件名只允许字母、数字、下划线、点、短横线；
- `enabled=true`、`on_mismatch=block`；
- 清单必须带数字签名；
- 更新时游戏不能运行。

补丁不是“覆盖整个客户端”的通用 zip，不能借它替换 `Script.pvf` 或 `DFO.exe`。

## 8. 服务端整包分发

服务端可以用 `client_resources.json` + `client_resources.zip` 提供整包下载。文件放在 `USDOF_REPO_ROOT` 根目录，由 `server_proto/login/client_resources.py` 通过 HTTPS 流式发送。

`client_resources.json` 只允许三个字段：

```json
{
  "sha256": "<client_resources.zip 的 SHA-256>",
  "bytes": 16460979526,
  "pvf_sha256": "<当前 Script.pvf 的 SHA-256>"
}
```

约束：

- `client_resources.zip` 必须是普通文件，不能是符号链接；
- `bytes` 必须与实际大小一致，且小于 32GB；
- `pvf_sha256` 必须等于当前启用发布记录的 `file_sha256`；
- 只允许 HTTPS；下载并发上限 3；
- 清单/包不一致时返回 503，不会发送半个文件。

如果只是局域网测试，仍建议用 HTTPS；登录器默认拒绝非 HTTPS 下载地址。

## 9. 从 90JP 迁移过来的经验

| 经验 | 在 90UD 的用法 |
|---|---|
| 先校验大小 + SHA-256，再解压 | 保留；整包和 PVF 都要校验 |
| 顶层目录自动识别 | 90UD 包顶层是 `客户端/`，解压后改名/移动为 `USDOF/` |
| ASCII 包名 | 分发时改名 `90UD-client-YYYY-MM-DD.zip`，中文名只写文档 |
| BITS 断点续传 | 90UD 登录器用自己的 HTTPS 下载器；自建分发脚本可继续用 BITS |
| 备份/事务/回滚 | 登录器已内置；手工替换 PVF 时仍要先备份 |
| PowerShell 5.1 UTF-8 BOM | 新增 `.ps1` 必须遵守 |
| 不在 SSH 里启动 GUI | 登录器/游戏必须在本机交互桌面运行 |
| 更新前检查进程 | 登录器会检查 `DFO.exe`；手工操作也要先退出游戏 |

不适用：90JP 的 `Install-Client.ps1` / `Update-Client.ps1`、单机 loopback 限制、PVF rotate-right/XOR 加密、frida 掉落钩子、PVF guard。

## 10. 常见问题

**SHA-256 不一致**

- 下载被截断：重新下载；
- 百度网盘客户端做了“优化”或文件名被改：重新校验；
- 文档哈希是旧包：以当前发布记录为准。

**解压后缺少 `DFO.exe` 或 `Script.pvf`**

检查是否多套了一层 `客户端\客户端\`；ZIP 顶层只有一个 `客户端/`。

**登录器提示客户端不完整**

登录器必须在客户端根目录，且根目录同时有 `DFO.exe`、`Script.pvf`。不要只把登录器复制到桌面。

**更新时提示游戏正在运行**

完全退出 `DFO.exe`，包括残留进程；不要只关窗口。

**PVF 校验失败**

客户端 `Script.pvf` 与服务端发布记录的 `file_sha256` 不一致。重新让登录器更新，或把服务端 `USDOF_PVF_PATH` 指向正确的客户端 PVF。

**下载地址被拒绝**

登录器只接受 HTTPS，且不允许 URL 内嵌账号密码。检查 `download_url` / `client_download_url`。

**磁盘不足**

整包 15.3GiB，解压 19.0GiB，再加备份/临时文件；至少留 60GB。

## 11. 回滚

- 客户端整包：登录器更新事务会保留回滚副本；手工安装时保留原 `USDOF` 目录或整包 zip。
- PVF：保留修改前 `Script.pvf`，并保留发布记录；不要只留“改过的表”。
- DLL 补丁：保留 `us_extend_dll` 原文件；补丁清单的 `on_mismatch=block` 会在不匹配时阻止启动，不要用旧 DLL 硬顶。
- 数据库/发布记录：按 GM 的备份恢复，不要只回滚客户端。
