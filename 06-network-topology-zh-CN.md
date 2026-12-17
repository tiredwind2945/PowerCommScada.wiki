# 06 · 网络链路与部署边界

[中文 Wiki 首页](https://github.com/tiredwind2945/PowerCommScada/wiki/Home-zh-CN) · [English](https://github.com/tiredwind2945/PowerCommScada/wiki/06-network-topology) · [系统架构](https://github.com/tiredwind2945/PowerCommScada/wiki/01-architecture-zh-CN)

[![网络链路：独立模式的 Unix 套接字、纳管双向 TLS 与现场数据方向](https://raw.githubusercontent.com/tiredwind2945/PowerCommScada/main/docs/images/architecture/network.zh-CN.webp)](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/architecture/network.zh-CN.svg)

## 各条链路怎么读

| 链路 | 传什么 | 边界 |
| --- | --- | --- |
| **浏览器 ↔ Web 服务** | 同源访问配置、查询和实时订阅，通过 HTTP / WebSocket；启用 Web TLS 时使用 HTTPS / WSS。 | 浏览器不直连现场设备或数据库。 |
| **本机 Web ↔ Forward** | 通过 Unix 套接字交换配置、运行状态和点值。 | 仅独立部署使用；两个进程在同一台机器上。SQLite 是本地存储，不是独立网络服务。 |
| **Forward ↔ SCADA Server** | 节点向中心上送点值、SOE、运行状态；中心向节点发布配置和已授权控制。 | Forward 主动建立双向 TLS；表中是同一纳管链路上的消息方向，不是各占一个端口。 |
| **现场设备 ↔ Forward** | IEC 104 或 IEC 61850 MMS 现场通信。 | 图中箭头只表示采集数据方向，不是建连方向，也不展开全部控制或协议交互。 |
| **Forward → 上级系统** | IEC 104 数据上送，包含支持的 MMS 数据映射。 | 辅控与集控的上级明文 IEC 104 只上送数据；已授权控制走单独路径。 |

中心不可达时，纳管节点仍可按已生效配置采集并原始转发；中心订阅可能转为陈旧状态。失联不等于获得下令权限。MySQL 属于纳管 SCADA 实例，不是现场接入接口。

图中仅展示逻辑部署，不是端口开放清单或现场拓扑。安装见[部署指南](https://github.com/tiredwind2945/PowerCommScada/blob/main/packaging/product/ONE-CLICK.md)，下令与反馈边界见[控制与权限](https://github.com/tiredwind2945/PowerCommScada/wiki/04-control-and-trust-zh-CN)。
