# 清风 1031（85 级）文档归档

本目录是 **清风-1031 / 85 级 DNF 服务端仓库**（[`firestrongarch/dnf`](https://github.com/firestrongarch/dnf)）的中文文档副本，复制到 90UD 仓库用于对照和复用经验。

- 复制日期：2026-11-30
- 源仓库最新文档提交：`0ed3a59`（`docs: drop three beads/emblems and remove sanguo boxes`）
- 敏感参数（数据库密码、GM 密码、ZeroTier 网络/虚拟 IP、HMAC 密钥）在公开版本中已脱敏或只保留占位符。

## 文件

| 文件 | 内容 |
|---|---|
| [`AGENTS.md`](AGENTS.md) | 85 服协作、运行架构、关键路径、踩坑规则 |
| [`plan.md`](plan.md) | 85 服任务清单、逐项改动记录、回滚点 |
| [`README-85.md`](README-85.md) | 85 服所属的 llnt/dnf Docker 仓库 README（含部署参数，密码已脱敏） |
| [`skill.md`](skill.md) | PVF / frida / 客户端与服务端生效面的操作手册 |
| [`开发日志.md`](开发日志.md) | 85 服逐次改动、验证证据、根因与回滚 |
| [`与原仓库总体改动.md`](与原仓库总体改动.md) | 85 服相对原仓库的总体改动总览 |
| [`guard.md`](guard.md) | 85 服 PVF guard 的源码/构建/部署说明（90UD 不使用这套 guard） |

## 重要边界

- 这些文档描述的是 **85 级清风-1031 服务端**，不是 90UD 的运行说明。
- 85 服的 PVF 是 **rotate-right 26 + XOR / zlib CRC** 体系；90UD 是 **NKPI + LCG**，不能直接套用 85 服的 PVF 加密/CRC 脚本。
- 85 服的 frida Boss 额外池、券、槽位、`add_slot_flag`、单机 loopback、PVF guard、ZeroTier 组网等，都不适用于 90UD。
- 可复用的是：大包/SHA-256 校验、备份回滚、客户端/服务端 PVF 一致、表值/阈值修改纪律、PowerShell 5.1 注意事项、测试清单。

90UD 自己的运行、客户端和 PVF 说明见：

- [`../client-package.md`](../client-package.md)
- [`../pvf.md`](../pvf.md)
- [`../90jp-experience.md`](../90jp-experience.md)
- 仓库根目录 [`../../AGENTS.md`](../../AGENTS.md)
