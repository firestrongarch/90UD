# 从 90JP 迁移的经验

本文记录 90JP（90 级日服 Windows 单机版）项目中可复用到 90UD 的经验，以及**不能直接套用**的部分。90UD 是多人服务端源码，运行架构、PVF 格式和更新协议都与 90JP 不同。

## 1. 两个项目是什么

| 项目 | 90JP | 90UD |
|---|---|---|
| 类型 | 第三方 Windows 单机版整合包 | 可自建的 90 级多人服务端源码 |
| 服务端 | `arad-local-release-v3`，只监听 127.0.0.1 | Python 3.12.10 服务端 + Go GM/中继 |
| 客户端 | 12.47GB，`ARAD.exe` | 16.46GB，`DFO.exe` |
| 登录 | 单机无登录/注册 | WPF 登录器 + HTTPS + GM |
| PVF | 85/90JP 格式（rotate-right + XOR） | NKPI + LCG |
| 更新 | 90JP 自写 PowerShell/BITS 脚本 | 登录器签名更新 + PVF 发布记录 |

## 2. 可复用 / 不可复用

| 经验 | 是否适用 | 说明 |
|---|---|---|
| 先校验大小 + SHA-256，再解压 | ✅ | 90UD 整包 16.46GB，必须校验 |
| ZIP 顶层目录识别 | ✅ | 90UD 顶层是 `客户端/`，目标是 `USDOF/` |
| 大文件用 7-Zip/tar，不用资源管理器 | ✅ | 解压后约 20.44GB |
| 至少预留 2 倍以上磁盘 | ✅ | 建议 60GB 空闲 |
| ASCII 包名/URL | ✅ | 避免 BITS、URL 编码、解压工具问题 |
| BITS 断点续传 | ⚠️ | 90UD 登录器用自己的 HTTPS 下载器；自建分发脚本可用 BITS |
| 版本文件 + 补丁清单 | ✅ | 90UD 用发布记录/签名清单，设计思想相同 |
| 更新前备份、事务、回滚 | ✅ | 90UD 登录器已内置；手工改 PVF 仍要备份 |
| PowerShell 5.1 UTF-8 BOM | ✅ | 新增 `.ps1` 必须遵守 |
| 更新前检查游戏进程 | ✅ | 90UD 检查 `DFO.exe` |
| 不在 SSH 里启动 GUI | ✅ | 登录器/游戏需要交互桌面 |
| PVF 先备份、改后全量校验 | ✅ | 流程适用 |
| 客户端/服务端 PVF 必须一致 | ✅ | 90UD 默认共用 `USDOF/Script.pvf` |
| PVF rotate-right 26 + XOR | ❌ | 90UD 是 NKPI + LCG，使用 `gm_manager/pvf_codec.go` |
| `zlib.crc32` 文件/树 CRC | ❌ | 90UD 用 SHA-256、NKPI 结构校验、codec 验证 |
| frida Boss 额外池/券/槽位 | ❌ | 90UD 是 Python 服务端，没有 frida 钩子 |
| 单机 loopback / 无登录注册 | ❌ | 90UD 是多人服务端 |
| PVF guard / ZeroTier 参数 | ❌ | 90UD 用登录器签名更新，不套 90JP guard |
| `add_slot_flag` / 70 券 | ❌ | 85 服数据库/客户端逻辑，90UD 不适用 |

## 3. 90JP 的包处理经验（可直接用）

### 3.1 先校验再解压

```powershell
$zip = 'D:\BaiduNetdiskDownload\客户端.zip'
(Get-Item $zip).Length
(Get-FileHash $zip -Algorithm SHA256).Hash.ToLower()
```

当前 90UD 测试包：

```text
size   16460979526
sha256 189c61b7b77b5f7a714c3e2f4bab04306b6bc98e11c3a79097c9679427f78e8a
```

### 3.2 顶层目录

90UD ZIP 顶层是 `客户端/`；解压后把内容放到：

```text
D:\Games\90UD\USDOF\
```

确认 `DFO.exe`、`Script.pvf`、`90US 自建登录器.exe` 都在这一层。不要多套一层 `客户端\客户端\`。

### 3.3 备份和版本

90JP 的做法是安装时写 `.90jp-version`、更新前备份到 `.90jp-backup/<version>/`。90UD 的登录器已经用发布记录、签名清单和更新事务实现了同类能力；手工操作时仍要：

- 改 PVF 前备份 `Script.pvf`；
- 改发布记录/`client_resources.json` 前备份；
- 保留旧客户端整包或旧 PVF，直到新版本实测通过。

### 3.4 磁盘和路径

- 压缩包 15.3GiB + 解压 19.0GiB + 备份/临时文件；
- 建议至少 60GB 空闲；
- 目标盘 NTFS；
- 路径尽量短、ASCII；
- 不要用资源管理器直接解压 15GB 包。

## 4. PowerShell 经验

90JP 踩过的坑，90UD 同样适用：

- Windows PowerShell 5.1 对无 BOM 的 UTF-8 中文脚本按 ANSI 解析，容易语法错误；新增 `.ps1` 保存为 **UTF-8 with BOM**。
- 执行策略可能禁止脚本；用 `.bat` 包一层，或：

  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File .\script.ps1
  ```

- 中文文件名在 BITS/URL/解压工具里容易出问题；分发包名用 ASCII。
- 长路径/深层目录可能触发 260 字符限制；目标路径尽量短。
- 不要通过 SSH 启动 WPF/GUI；SSH 只做构建、文件和服务端控制台。

## 5. PVF 经验（只迁移流程，不迁移格式）

可以迁移：

- 改前备份；
- 先确认生效方（客户端 HP/死亡 vs 服务端经验/掉落）；
- 客户端和服务端使用同一份 PVF；
- 表值类型/阈值顺序要确认；
- 改后全量校验并进游戏实测；
- 记录回滚点。

不能迁移：

- 90JP 的 rotate-right 26 + XOR；
- `zlib.crc32` 单文件/树 CRC；
- 90JP 的 Python 补丁脚本；
- frida 掉落/券/槽位逻辑；
- 单机 loopback、PVF guard、ZeroTier。

90UD 的 PVF 操作见 [`pvf.md`](pvf.md)：NKPI + LCG，使用 `server_proto/pvf/nkpi_reader.py`、`gm_manager/pvf_codec.go`、`pvf_rekey.go`。

## 6. 如果要在 90UD 复刻 90JP 的“一键安装”

90UD 的更新逻辑已经在登录器里（`PythonResourceUpdater` / `PythonPatchUpdater`），不建议再写一套会绕过签名/事务的更新器。

如果只是想要“首次整包安装”的便利，可以新增一个**只做校验/解压/放置**的辅助脚本，例如：

```text
scripts/Install-Client.ps1
```

职责限制：

- 只校验 zip 大小 + SHA-256；
- 只解压到 `USDOF/`；
- 不修改 `launcher.json`、`server-cert.pem`、`密钥与校验.json`；
- 不接管登录器的更新流程；
- 不提交客户端文件。

这样既保留 90JP 的安装体验，又不会和 90UD 的签名更新冲突。

## 7. 验证清单

- [ ] 客户端 zip 大小/SHA-256 正确
- [ ] 解压后 `DFO.exe`、`Script.pvf`、`90US 自建登录器.exe` 同级
- [ ] `Script.pvf` SHA-256 等于服务端发布记录 `file_sha256`
- [ ] 登录器能识别客户端根目录
- [ ] 服务端 `USDOF_PVF_PATH` 指向同一份 PVF
- [ ] 更新时游戏已退出
- [ ] 更新后客户端/服务端 PVF 一致
- [ ] 进游戏验证 HP/掉落/商店等实际效果
- [ ] 保留旧包/旧 PVF/发布记录，能回滚
