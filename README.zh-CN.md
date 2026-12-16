# Wendougee 开放协议

**语言：** [English](./README.md) · **简体中文**

Wendougee 产品的官方开放协议文档。本仓库供实现与 Wendougee 产品互操作的主机软件或设备固件的开发者参考。

## 协议索引

| 协议 | 适用机型 | 传输方式 | 版本 | 状态 | 规范文档 |
|---|---|---|---|---|---|
| Wendougee Scale BLE 协议 | DATA-S、LITA、SIGMA | 低功耗蓝牙（GATT） | 2.2.0 | 已发布 | [English（参考版本）](./wendougee-scale.md) · [简体中文](./wendougee-scale.zh-CN.md) |

上表是本仓库已发布协议的权威索引。每份协议都有独立的版本化规范文档。后续协议将作为独立文档添加至此。

## 设备接入与社区

需要接入 Wendougee 协议的设备厂商须加入 [Wendougee 官方 Discord 社区](https://discord.gg/2U6wna55H5)，并联系管理员登记准入的产品标识前缀。

对于 Wendougee Scale BLE 协议，设备广播的 Complete Local Name 为 `<产品标识前缀>_<唯一识别码>`，例如 `wendougee_000001`、`wendougee_000002`。每台设备必须使用唯一名称，以避免冲突。

## Wendougee Scale BLE 协议

Wendougee Scale BLE 协议定义了主机应用与受支持机型上的 Wendougee 秤之间通信所用的低功耗蓝牙 GATT 接口和应用层协议。

**完整规范：** [English（规范性参考）](./wendougee-scale.md) · [简体中文](./wendougee-scale.zh-CN.md)

| 字段 | 值 |
|---|---|
| 文档标识 | WENDOUGEE-SCALE-BLE |
| 规范版本 | 2.2.0 |
| 状态 | 已发布 |
| 发布日期 | 2026-12-16 |
| 适用机型 | DATA-S、LITA、SIGMA |
| 最低 APP 版本 | 3.3.0+ |
| 许可 | MIT |

### 适用机型、固件与 APP 要求

Wendougee 官方 APP 版本须为 3.3.0 或更高版本。

| 机型 | 主机固件版本 | 蓝牙固件版本 | 备注 |
|---|---|---|---|
| DATA-S | 18713 | 208 | |
| LITA | 22439 | 325 | 固件目前为 BETA 版本。 |
| SIGMA | 22439 | 325 | 开放协议目前为 BETA。 |

**SIGMA BETA 准入。** 请联系管理员并提供设备编号，可在后台开启 SIGMA 的开放协议。

### APP 下载

#### 应用市场最新版本

从官方页面下载 Wendougee APP 最新版本：<https://app.wendougee.com/>。

<a href="https://app.wendougee.com/"><img src="./assets/app-download-qr.png" alt="Wendougee APP 应用市场最新版本下载二维码" width="220"></a>

#### 日常 BETA 版本

也可下载日常 BETA 版本 APP：<https://dqr.cn/oeSKLn/qyAKX7B>。

<a href="https://dqr.cn/oeSKLn/qyAKX7B"><img src="./assets/app-download-beta-qr.png" alt="Wendougee APP 日常 BETA 版本下载二维码" width="220"></a>

使用手机扫描任一二维码即可打开对应的下载页面。日常 BETA 版本更新可能更频繁，稳定性可能低于应用市场最新版本。最低支持版本为 3.3.0+。

### GATT 接口速览

| 项目 | UUID | 属性 |
|---|---|---|
| 服务 | `E10355E4-C3F8-41FA-A5CF-C4B7CEE9A553` | Primary Service |
| 通知特征 | `D34FA498-51AE-4541-89D7-1B4CBE708534` | Notify |
| 写入特征 | `7CF726E0-ADE3-4AEB-9F6F-6C35999CEA72` | Write |
| 保留特征 | `2CAC5372-FFE4-4958-89F0-17B29A148366` | Read（保留） |

### 帧格式速览

| 帧头 | 命令 ID | 长度 | 数据 | FCS |
|---|---|---|---|---|
| 1 字节，固定为 `0x54` | 1 字节 | 1 字节：数据长度 | 可变：与命令相关 | 1 字节：命令 ID、长度和数据的异或值 |

### 命令速览

| 命令 ID | 命令 | 方向 |
|---|---|---|
| `0x01` | 重量报告 | 秤 → 主机 |
| `0x03` | 电池电量报告 | 秤 → 主机 |
| `0x04` | 版本响应 | 秤 → 主机 |
| `0x05` | 版本请求 | 主机 → 秤 |
| `0x06` | 工作模式设置 / 报告 | 主机 → 秤；秤 → 主机 |
| `0x07` | 重量单位设置 / 报告 | 主机 → 秤；秤 → 主机 |
| `0x08` | 机器编号设置 / 报告 | 主机 → 秤；秤 → 主机 |

以上表格仅为速查信息。字段定义、约束、示例帧、测试向量、修订历史与兼容性说明以链接的规范文档为准；英文版为规范性参考版本。

## 文档约定

- 每份协议均以独立文件记录，文件位于仓库根目录，命名为 `wendougee-<protocol>.md`。
- 每份协议文档均包含元数据区块，列明文档标识、版本、状态、发布日期与许可。
- 上方协议索引表是已发布协议的权威清单。新增协议时，应在该表中添加一行，并在其下方添加对应的摘要章节。
- 协议状态为以下之一：**Draft**（评审中）、**Published**（当前正式版本）或 **Deprecated**（已被取代或撤销）。
- 版本号采用 `MAJOR.MINOR.PATCH`：不兼容的协议变更递增 `MAJOR`，向后兼容的新增内容递增 `MINOR`，编辑性更正递增 `PATCH`。
- 每份规范均维护各自的修订历史。README 仅显示当前版本。
- 英文是协议文档的参考语言。提供译本时，必须链接到英文原版，注明所翻译的英文版本，并注明英文文档为权威版本。
- 译本文件名在 `.md` 扩展名前使用 BCP 47 语言标签，例如 `wendougee-scale.zh-CN.md` 和 `README.zh-CN.md`。
- 共享图片和其他二进制资源存放在 `assets/` 目录中。

## 参与贡献

欢迎通过仓库的 Issue 和 Pull Request 提出问题、更正和建议。若 Pull Request 涉及协议行为变更，应同时更新规范正文、修订历史以及协议索引中显示的版本。

## 许可

本仓库内容采用 MIT 许可协议。详见 [LICENSE](./LICENSE)。
