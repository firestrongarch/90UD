# AGENTS.md — 90UD 协作与运维说明

本仓库是 **90USDFO 90 级版本**的源码快照：Python 游戏服务端、WPF 玩家登录器、Go GM 后台/组队中继，以及 Windows 原生辅助模块。目标运行环境是 **Windows x64**。

## 先读

- [`README.md`](README.md)：项目架构、构建与启动。
- [`docs/client-package.md`](docs/client-package.md)：客户端整包、安装、更新与发布。
- [`docs/pvf.md`](docs/pvf.md)：PVF 修改、校验与发布。
- [`docs/90jp-experience.md`](docs/90jp-experience.md)：从 90JP 迁移过来的经验与适用边界。
- [`docs/清风1031/README.md`](docs/清风1031/README.md)：清风 85 级（1031）完整文档归档（已脱敏；PVF/更新机制与 90UD 不同）。

## 目录

| 路径 | 内容 |
|---|---|
| `server_proto/` | Python 3.12.10 x64 游戏服务端 |
| `server-pack-win10/` | Windows 辅助模块、启动器与打包逻辑 |
| `player_launcher/` | WPF 登录器、Go bootstrap、桥接与 x86 原生辅助 |
| `gm_manager/` | Go GM 后台（账号、邮件、CDK、发布、PVF） |
| `party_relay/` | Go 组队中继（UDP / 安全 WebSocket） |
| `USDOF/` | 本地客户端目录（`DFO.exe` + `Script.pvf`），不入库 |
| `client_resources.json` / `client_resources.zip` | 服务端整包发布文件，不入库 |

## 必须遵守

1. **主分支是 `main`**，不要强推、不要改写已发布历史。
2. **不要提交二进制和运行数据**：客户端、`Script.pvf`、`.NPK`、`.exe`、`.dll`、SQLite、证书、私钥、日志、构建产物都已在 `.gitignore` 排除。不要 `git add -f`。
3. **版本必须匹配**：服务端固定 CPython **3.12.10 x64**；原生 `.pyd` 的 ABI 与 CPython 版本绑定；GM/中继使用 **Go 1.26**；WPF 用 **.NET 8 SDK** 构建，运行目标 **.NET 6 Windows x86**；原生辅助模块用 **x86 MSVC**。
4. **客户端根目录必须同时有 `DFO.exe` 和 `Script.pvf`**；单文件登录器 `90US 自建登录器.exe` 必须放在同一个目录。缺一个，登录器会拒绝启动。
5. **服务端和客户端必须使用同一份 `Script.pvf`**。默认路径是 `<repo>/USDOF/Script.pvf`；需要换位置时用 `USDOF_PVF_PATH` 指定，不要复制出第二份长期维护。
6. **PVF 不是 85/90JP 的格式**：90UD 是 **NKPI + LCG**，不是 rotate-right 26 + XOR。修改必须走 `server_proto/pvf/nkpi_reader.py`、`gm_manager/pvf_codec.go`、`gm_manager/pvf_rekey.go` 和 `server_proto/pvf/native`，不要套用 90JP 的 PVF 加密脚本。
7. **改 PVF 前必须备份**；改完必须校验文件树/内容、清理服务端 PVF 缓存、重启服务端，并让客户端通过登录器更新到同一 SHA-256。
8. **客户端更新只走登录器的签名流程**：`PythonResourceUpdater` / `PythonPatchUpdater`。不要在游戏运行时替换 `Script.pvf`、`us_extend_dll`、`launcher.json`、`server-cert.pem` 或 `密钥与校验.json`。
9. **客户端整包很大**：当前测试包 16,460,979,526 字节，解压后约 20.44GB。至少预留 **60GB** 空闲磁盘；用 7-Zip 或 `tar.exe`，不要用资源管理器直接解压。
10. **PowerShell 5.1 兼容**：仓库里的 `.ps1` 如需新增，保存为 **UTF-8 with BOM**，避免中文在 Windows PowerShell 5.1 下按 ANSI 解析。
11. **包名和 URL 用 ASCII**：中文文件名只写在文档里；分发时改成 `90UD-client-YYYY-MM-DD.zip` 这类名字，避免 BITS、URL 编码和解压工具问题。
12. **不要通过 SSH 启动 GUI**：WPF 登录器、GM 桌面端和游戏客户端需要交互式桌面；SSH 只用于构建、文件操作和服务端控制台。
13. **数据库、发布记录、证书、端口变更前先备份并确认**；不要把管理令牌、证书私钥、玩家数据库写进仓库或日志。
14. 文档使用中文；改代码时同步更新 `README.md`、本文件和对应的 `docs/`。

## 关键路径与环境变量

| 变量 / 路径 | 说明 |
|---|---|
| `USDOF_PVF_PATH` | 服务端运行时 `Script.pvf`；默认 `<repo>/USDOF/Script.pvf` |
| `USDOF_CLIENT_DIR` | 客户端目录覆盖；默认 `<repo>/USDOF` |
| `USDOF_SERVER_HOME` | 服务端根；分享包为 `<root>/runtime/server` |
| `USDOF_REPO_ROOT` | 分享包根；`client_resources.json` / `client_resources.zip` 所在目录 |
| `USDOF_SQLITE_DB` | SQLite 游戏库覆盖 |
| `USDOF_NATIVE_CORE` | `0` Python / `shadow` 对比 / `1` 原生 |
| `USDOF_NATIVE_PORT_WAIT` | `0` 使用 Python 兼容等待分支 |
| `USDOF_NATIVE_SERVER_PROCESS` | `0` 使用 Python `Popen` 兼容分支 |
| `USDOF_GM_WINRM_*` | GM 远程部署的 WinRM 账号、机器名、部署根 |

默认端口：频道 `7001`、游戏 `10052`、控制 `17600`、登录/更新 `17602`。以实例配置为准。

## 本地客户端包

当前 Windows 测试机上的包：

| 项目 | 值 |
|---|---|
| 文件 | `D:\BaiduNetdiskDownload\客户端.zip` |
| 压缩大小 | `16,460,979,526` 字节（约 15.3 GiB） |
| SHA-256 | `189c61b7b77b5f7a714c3e2f4bab04306b6bc98e11c3a79097c9679427f78e8a` |
| 条目 | 8,666（8,495 个文件 + 171 个目录） |
| 顶层目录 | `客户端/` |
| 解压后 | `20,440,471,808` 字节（约 19.0 GiB） |

关键文件：

| 文件 | 大小 |
|---|---:|
| `DFO.exe` | 87,183,360 |
| `Script.pvf` | 108,547,994 |
| `90US 自建登录器.exe` | 148,870,495 |
| `us_extend_dll/usdof_cn_fix.dll` | 200,704 |

当前解压出的 `Script.pvf` SHA-256：

```text
75610d4a9207cd967330168a032249baa67ae630a5658982657f142cb16a988c
```

该值应与服务端当前发布记录的 `file_sha256` 一致；换包或改 PVF 后以实际发布记录为准。

安装目标：

```text
D:\Games\90UD\
├── server_proto\
├── player_launcher\
├── gm_manager\
├── party_relay\
└── USDOF\                 # 客户端解压到这里
    ├── DFO.exe
    ├── Script.pvf
    ├── 90US 自建登录器.exe
    ├── us_extend_dll\
    └── ImagePacks2\
```

如果把客户端放在别处，设置 `USDOF_CLIENT_DIR` 或 `USDOF_PVF_PATH`；不要让服务端和客户端各维护一份不同的 PVF。

## PVF 与发布

- 服务端只读 `Script.pvf`；默认与客户端共用 `USDOF/Script.pvf`。
- PVF 发布记录在 GM 库的 `gmkit_pvf_releases` / `gmkit_pvf_current`，字段包括 `pvf_version`、`file_sha256`、`key_set`、`download_url`、`client_download_url`、`enabled`。
- 发布整包时，`client_resources.json` 的 `pvf_sha256` 必须等于当前发布记录的 `file_sha256`；`client_resources.zip` 由登录服务以 HTTPS 流式发送。
- 改 PVF 后，服务端缓存（如 `pvf_directory.bin`、索引缓存）必须失效或删除，再重启服务端；只重启客户端不算生效。
- 详细流程见 [`docs/pvf.md`](docs/pvf.md)。

## 更新与补丁

- 客户端整包：登录器按发布记录下载，校验签名清单和 `Script.pvf` SHA-256，事务式备份/替换；下载上限 32GB，解压上限 64GB。
- 客户端补丁：`client_patches` 只允许 `us_extend_dll/*.dll`，单文件 256B~768KB，最多 50 个，`on_mismatch=block`；清单必须带数字签名。
- 更新期间必须退出 `DFO.exe`；登录器会检测客户端进程并拒绝覆盖。
- 登录器、`launcher.json`、`server-cert.pem`、`密钥与校验.json` 不允许被更新包覆盖。

## 常用验证

```powershell
# 服务端参数与启动
python .\server_proto\start.py --help

# 原生会话启动器自检（构建后）
server_proto\start\usdof_session_launcher.exe --check

# Go 组件
cd gm_manager; go test ./...
cd ..\party_relay; go test ./...

# WPF / 登录器
dotnet build .\player_launcher\wpf\DNFLogin.csproj

# 客户端完整性
Test-Path .\USDOF\DFO.exe
Test-Path .\USDOF\Script.pvf
(Get-FileHash .\USDOF\Script.pvf -Algorithm SHA256).Hash.ToLower()
```

## 90JP 经验边界

| 90JP 经验 | 90UD 是否适用 | 说明 |
|---|---|---|
| 15GB 客户端包的校验/解压/安装 | ✅ | 包体、磁盘、顶层目录、SHA-256 流程可直接复用 |
| BITS/HTTP 下载、断点续传、ASCII 包名 | ✅ | 登录器已有 HTTPS 更新；整包分发仍建议 ASCII 名 |
| PowerShell 5.1 UTF-8 BOM | ✅ | 新增 `.ps1` 必须遵守 |
| 备份、事务、回滚 | ✅ | 登录器已有更新事务；PVF/数据库仍要手动备份 |
| PVF 的 rotate-right 26 + XOR / CRC | ❌ | 90UD 是 NKPI + LCG，使用仓库自己的 codec |
| frida Boss 额外池/券/槽位 | ❌ | 90UD 是 Python 服务端，没有 frida 钩子 |
| 单机 loopback / 无登录注册 | ❌ | 90UD 是多人服务端，有登录器、GM、组队中继 |
| PVF guard / ZeroTier 参数 | ❌ | 90UD 使用登录器签名更新，不套 90JP guard |

## 变更记录

- 2026-11-28：加入本文件、客户端整包说明、PVF 修改说明和 90JP 经验迁移表；记录当前客户端包大小与 SHA-256。
