# PowerCommSCADA 架构 Wiki

[Read in English](https://github.com/tiredwind2945/PowerCommScada/wiki/Home)

[中文 README 与截图](https://github.com/tiredwind2945/PowerCommScada/blob/main/README.zh-CN.md) · [English portfolio](https://github.com/tiredwind2945/PowerCommScada/blob/main/README.md) · [中文项目导览](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/PROJECT-GUIDE.zh-CN.md) · [界面图册](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/product/GALLERY.zh-CN.md) · [源码架构视图](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/architecture/%E6%9E%B6%E6%9E%84%E8%A7%86%E5%9B%BE.md)

PowerCommSCADA 面向变电站采集转发、电力辅控和集控。三种业务共用一个 React Web 应用和点表维护组件；现场协议由 Forward 进程处理，SCADA Server 负责工程、授权及运行数据服务。通信和运行编排复用外部 PowerCommFramework，不在 Web 或中心服务中再实现一套协议栈。

## 按你关心的问题阅读

| 问题 | 章节 |
| --- | --- |
| 三套业务为何能共用 Web？中心和节点怎样划分？ | [01 · 总体架构与模块边界](https://github.com/tiredwind2945/PowerCommScada/wiki/01-architecture-zh-CN) |
| 一个现场点从设备到点表、上级系统和历史库走哪几条路？ | [02 · 采集、转发与实时数据](https://github.com/tiredwind2945/PowerCommScada/wiki/02-data-flow-zh-CN) |
| 为什么「已保存」「已发布」和「节点已生效」要分别核对？ | [03 · 工程配置与发布](https://github.com/tiredwind2945/PowerCommScada/wiki/03-publication-zh-CN) |
| 预置、直控、协议回执和独立反馈有哪些不同？ | [04 · 控制、权限与故障边界](https://github.com/tiredwind2945/PowerCommScada/wiki/04-control-and-trust-zh-CN) |
| 怎么部署、排障，以及哪些能力有实测记录？ | [05 · 部署、运维与验证](https://github.com/tiredwind2945/PowerCommScada/wiki/05-operations-and-qa-zh-CN) |
| 哪些是本机通信，哪些跨网连接？ | [06 · 网络链路与部署边界](https://github.com/tiredwind2945/PowerCommScada/wiki/06-network-topology-zh-CN) |
| 断线之后怎么区分现值恢复和历史事件补传？ | [07 · SOE 断线与恢复](https://github.com/tiredwind2945/PowerCommScada/wiki/07-soe-recovery-zh-CN) |

## 一张图看清主链路

[![系统架构：共享 React Web、独立和纳管服务、Forward 节点](https://raw.githubusercontent.com/tiredwind2945/PowerCommScada/main/docs/images/architecture/architecture.zh-CN.webp)](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/architecture/architecture.zh-CN.svg)

### 网络链路与通信边界

[![网络链路：独立模式的 Unix 套接字、纳管双向 TLS 与现场数据方向](https://raw.githubusercontent.com/tiredwind2945/PowerCommScada/main/docs/images/architecture/network.zh-CN.webp)](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/architecture/network.zh-CN.svg)

[查看网络链路和部署边界](https://github.com/tiredwind2945/PowerCommScada/wiki/06-network-topology-zh-CN)

三种业务都支持 IEC 104 和 IEC 61850 MMS 采集，也支持 MMS 采集后映射到 IEC 104 上送。不支持原生 IEC 61850 转发。普通采集转发模式不走图中的纳管中心路径。本机 Web 通过 Unix 套接字管理 Forward，使用 SQLite 保存本机配置。纳管控制必须从已认证的中心入口进入；**上级明文 IEC 104 只收数，并未开启下令**。

## 推荐的 5 分钟阅读路线

1. 在 [中文 README](https://github.com/tiredwind2945/PowerCommScada/blob/main/README.zh-CN.md) 看实时点表和辅控站区截图。
2. 顺着 [数据流](https://github.com/tiredwind2945/PowerCommScada/wiki/02-data-flow-zh-CN) 看同一逻辑点如何服务不同消费者。
3. 看 [发布](https://github.com/tiredwind2945/PowerCommScada/wiki/03-publication-zh-CN) 与 [控制](https://github.com/tiredwind2945/PowerCommScada/wiki/04-control-and-trust-zh-CN) 的失败场景；这是区分「配置写进了数据库」和「系统可以信赖结果」的关键。
4. 到 [验证索引](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/verification/README.md) 检查测试条件、样本和原始证据。隔离测试、现场投运与正式交付分别核验。
