# PVF 修改、校验与发布

本文是 90UD 的 PVF 操作说明。**先看这一条：90UD 的 PVF 不是 85/90JP 的 rotate-right 26 + XOR 格式，而是 NKPI + LCG。** 90JP 的 PVF 加密脚本不能直接用于 90UD。

## 1. 谁负责什么

| 功能 | 实际生效方 | 结论 |
|---|---|---|
| 怪物 HP / 死亡 | 客户端本地 PVF 为主 | 只改服务端，客户端仍按旧血量死亡 |
| 怪物/通关经验 | 服务端 | 改服务端 PVF 后重启 |
| 普通/深渊掉落 | 服务端 | 改掉落表或服务端逻辑 |
| 地图、怪物显示、UI | 客户端 PVF | 客户端必须使用同一份 PVF |
| 商店显示/价格 | 客户端 + 服务端 | 两边 PVF 必须一致 |

90UD 的默认布局是服务端直接读客户端目录里的 `Script.pvf`，所以大多数情况下两边天然是同一份。只要有人复制出第二份、或用 `USDOF_PVF_PATH` 指向旧文件，就会出现“服务端正常、客户端没变化”。

## 2. 路径与缓存

| 项目 | 默认/说明 |
|---|---|
| 客户端 PVF | `<repo>/USDOF/Script.pvf` |
| 服务端 PVF | 默认同客户端；`USDOF_PVF_PATH` 可覆盖 |
| 客户端目录 | `<repo>/USDOF`；`USDOF_CLIENT_DIR` 可覆盖 |
| 服务端根 | `server_proto`；分享包为 `<root>/runtime/server` |
| 开发期解包树 | `server_proto/data/pvf/unpack/`，仅离线对照，运行时禁读 |
| PVF 缓存 | `pvf_directory.bin` 等；绑定路径、SHA-256、profile、文件数、CPython/ABI 版本 |

规则：

- 不在 `server_proto/` 内放整包 `.pvf` 归档。
- 不在运行时读 `data/pvf/unpack/`。
- 改 PVF 后必须重启服务端；如果目录缓存没有自动失效，按现有启动流程删除/重建 `pvf_directory.bin`，不要手改缓存内容。
- 客户端和服务端不要各维护一份不同的 `Script.pvf`。

## 3. 备份

改之前至少备份：

```powershell
$pvf = 'D:\Games\90UD\USDOF\Script.pvf'
Copy-Item $pvf "$pvf.bak-$(Get-Date -Format yyyyMMdd-HHmmss)"
```

同时备份：

- 当前发布记录（`pvf_version`、`file_sha256`、`key_set`、下载 URL）；
- `client_resources.json`（如果使用整包分发）；
- SQLite 游戏库/玩家库（如果改动涉及发布或版本）；
- 登录器配置 `launcher.json`、`server-cert.pem`、`密钥与校验.json`（只备份，不要提交）。

## 4. 90UD 的 PVF 格式

90UD 使用 NKPI 容器：

- header magic：`nkpi`（小端 `0x69706B6E`）；
- header 48 字节；
- file entry 24 字节，group entry 8 字节；
- 文件体/名称/哈希/分组分别用 LCG 变换；
- 支持 `utility-guarded` 与 `us-zimo` 两种 profile；
- LCG 参数：`A=214013`、`INC1=2531011`、`INC_NAME=2531017`；
- `name_utf8`、`name_utf16`、`hash`、`group`、`body` 各有独立种子；
- 密钥段为 8 字节；发布记录的 `key_set` 是 96 位十六进制（48 字节，6 段）。

对应代码：

| 用途 | 文件 |
|---|---|
| Python 读取/解密/目录查询 | `server_proto/pvf/nkpi_reader.py` |
| 原生 PVF ABI | `server_proto/pvf/native/`（`usdof_pvf_native.cp312-win_amd64.pyd`） |
| GM 侧 PVF 打包/重加密/校验 | `gm_manager/pvf_codec.go`、`gm_manager/pvf_rekey.go` |
| 目录缓存 | `server_proto/pvf/index_cache.py`、`pvf_directory.bin` |
| 发布记录 | `server_proto/login/pvf_releases.py` |

**不要**把 85/90JP 的 `zlib.crc32` + rotate-right 26 + `crc ^ 0x81A79011` 流程套到 90UD。90UD 的完整性由文件 SHA-256、NKPI 结构校验、codec 的 `Verified`/内容等价检查共同保证。

## 5. 标准修改流程

1. **停服/停读**：停止服务端，确认没有进程在读 `Script.pvf`。
2. **备份**：PVF、发布记录、数据库、`client_resources.json`。
3. **确认 profile 和 key set**：当前 PVF 是 `utility-guarded` 还是 `us-zimo`；发布记录里的 `key_set` 是否与文件匹配。不要混用。
4. **用仓库工具修改**：优先用 `gm_manager` 的 PVF codec/rekey，或用 `nkpi_reader.py` 读取后按现有 writer 重建；不要手写加解密。
5. **重算 SHA-256**：对新 `Script.pvf` 计算 SHA-256。
6. **更新发布记录**：`pvf_version`、`file_sha256`、`key_set`、`download_url`、`client_download_url`、`enabled`。
7. **更新整包清单**（如果走 `client_resources.zip`）：`client_resources.json` 的 `pvf_sha256` 必须等于新发布记录的 `file_sha256`。
8. **重启服务端**：让新 PVF 和目录缓存生效；观察启动日志中的 PVF/索引加载结果。
9. **客户端更新**：通过登录器下载并校验新 PVF；确认客户端 `Script.pvf` 的 SHA-256 与服务端一致。
10. **进游戏实测**：不要只看静态文件或服务端日志。

## 6. 校验清单

- [ ] `nkpi_reader.py` 能完整加载新 PVF（文件数、group 数、目录查找正常）
- [ ] `gm_manager` codec 的 `Verified=true`，内容等价检查通过
- [ ] 新 PVF SHA-256 与发布记录一致
- [ ] `key_set` 与 PVF 实际密钥一致
- [ ] 客户端 `Script.pvf` SHA-256 与服务端一致
- [ ] 服务端重启后无 PVF/索引异常，频道正常
- [ ] 客户端登录器更新成功，未触发签名/哈希拦截
- [ ] 目标表的值重新解析正确
- [ ] 未修改文件抽样内容/长度一致
- [ ] 游戏内实际生效（HP、掉落、商店等按改动类型验证）
- [ ] 记录备份文件名、发布版本和回滚方法

## 7. 常见修改场景

### 7.1 怪物 HP

- 客户端才是 HP/死亡的权威；只改服务端不会让客户端怪物变硬。
- 必须让客户端更新到同一份 PVF；不要只替换服务端缓存。
- 改完在客户端实测一只怪的血条/击杀时间。

### 7.2 经验

- 经验由服务端计算；改服务端 PVF 后重启即可，客户端一般不需要更新。
- 关注 `[dungeon difficulty exp bonusrate]`、`[clear exp bonusrate]`、`[monster exp bonusrate]`、`[clear rank exp bonusrate]`。
- 改完实测一次通关经验，不要只看表值。

### 7.3 掉落 / 稀有度

- 普通怪、额外怪、可破坏物可能是多张表，必须一起改。
- `[basis of rarity dicision]` 的阈值必须保持递增；移动史诗/粉装区间时同步移动相邻阈值。
- 90UD 的掉落逻辑在 Python 服务端；如果改的是服务端逻辑而不是 PVF 表，重启服务端并看日志。

### 7.4 商店 / 装备池

- 商城索引、礼包、契约、租赁等逻辑在 `server_proto/game/shop/`；先读该目录的 README，不要只看 PVF。
- 物品/礼包的 PVF 元数据必须能被启动预热索引解析；缺失元数据会导致商品/礼包被过滤。
- 改 PVF 后重启服务端，观察商城索引日志。

### 7.5 字符串/名称

- 字符串表会改变索引和文件长度，风险高于数值修改。
- 90UD 使用 NKPI 目录/名称池；不要按 85 PVF 的 stringtable 结构硬套。
- 优先改现有字段，不要新增道具 ID；确需新增时按仓库现有 writer/索引流程完整重建并全量校验。

## 8. 从 90JP 迁移的经验

适用：

- 改前备份、改后全量校验；
- 客户端/服务端 PVF 必须一致；
- 先确认生效方（客户端 HP vs 服务端经验/掉落）；
- 表值类型要确认（float/int），不要按文本猜；
- 阈值/区间不能逆序；
- 改完必须进游戏实测；
- 记录备份和回滚点。

不适用：

- rotate-right 26 + XOR 加密；
- `zlib.crc32` 单文件/文件树 CRC 流程；
- frida Boss 额外池、券、槽位、`add_slot_flag`；
- 单机 loopback、PVF guard、ZeroTier 参数；
- 90JP 的 `Install-Client.ps1` / `Update-Client.ps1`。

## 9. 回滚

1. 停服。
2. 恢复备份的 `Script.pvf`。
3. 恢复发布记录/`client_resources.json`（如果已发布）。
4. 清理/重建 PVF 目录缓存。
5. 重启服务端。
6. 让客户端回滚到旧 PVF（登录器发布旧版本，或手工恢复客户端备份）。
7. 确认客户端/服务端 SHA-256 一致，再进游戏验证。

不要只回滚服务端而让客户端留在新 PVF；HP、地图、商店等客户端权威内容会不一致。
