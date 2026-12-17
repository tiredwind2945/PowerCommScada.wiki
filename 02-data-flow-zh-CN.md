# 02 · 采集、转发与实时数据

[Read in English](https://github.com/tiredwind2945/PowerCommScada/wiki/02-data-flow)

[返回中文首页](https://github.com/tiredwind2945/PowerCommScada/wiki/Home-zh-CN) · [上一章](https://github.com/tiredwind2945/PowerCommScada/wiki/01-architecture-zh-CN) · [下一章：工程发布](https://github.com/tiredwind2945/PowerCommScada/wiki/03-publication-zh-CN)

## 一个点的身份如何建立

假设要采集某设备的电流。工程先定义逻辑点，再给它配置当前来源：节点、通道、协议地址和输入绑定。转发侧引用该逻辑点，再单独配置目的地址。监控画面也引用工程点，不以 Excel 行号、名称相似度或转发地址来替代点身份。

| 名称 | 负责回答的问题 |
| --- | --- |
| 逻辑点 | 这个量在工程里是谁？类型、单位、稳定标识是什么？ |
| 来源绑定 | 当前由哪个节点、通道及协议地址提供这个值？ |
| 转发绑定 | 向哪个上级目标、用哪个目的地址和发送策略体现它？ |
| 工程修订、来源代次与会话代次 | 这条观测属于哪次发布、通道运行周期及认证连接？ |

IEC 104 采集配置公共地址、信息对象地址和点类型。三种业务均支持 IEC 61850 MMS 采集，可通过 SCL 选择接入点、报告实例及测点，也支持轮询。支持 MMS 采集转 IEC 104，不支持原生 IEC 61850 转发。进入统一运行点模型时保留可用源时标、接收时间和品质；映射到其他协议时要遵循目的协议的表达能力，不能假定无损。

[![点位全流程：点表导入、来源绑定、发布后用于实时显示、转发和纳管留史](https://raw.githubusercontent.com/tiredwind2945/PowerCommScada/main/docs/images/architecture/point-flow.zh-CN.webp)](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/architecture/point-flow.zh-CN.svg)

## 同一来源的三种消费路径

1. **转发**：Forward 按已生效映射向上级系统发送。源点观测、出口模型就绪、对端实际收到数据是不同阶段。配置中有映射并不证明已经发出，出站内部回执也不证明对端收到。
2. **实时显示**：纳管节点通过双向 TLS 向中心提供快照和增量。中心核对会话和已发布绑定后更新内存实时点库；浏览器按授权先取快照，再订阅增量。断线、换版或订阅失效后重取快照。旧检查点恢复的值标记为陈旧或待同步。
3. **SOE、告警与历史**：SOE 按事件身份处理，不把同值的不同事件合并。告警发生、恢复与人工确认分别记录。辅控、集控按已发布策略留史，查询历史无需把旧值冒充为实时值；独立采集转发提供有界本机 SOE 日志，不提供 SCADA 长期留史与报表。通信恢复不等于断线事件已补齐。

```mermaid
flowchart TD
    B["现场观测：值、来源、品质、时标"] --> F["Forward 运行点模型"]
    F --> A["按目的配置映射、转发"]
    F --> C["经认证的快照 / 增量与事件上送"]
    C --> R["中心内存实时点库"]
    R --> W["Web：授权快照 + 订阅"]
    C --> H["独立事件处理"]
    R --> P["按项目策略留史 / 规则计算"]
    H --> M[("MySQL：事件与业务历史")]
    P --> M
```

[SOE 断线恢复时间线](https://github.com/tiredwind2945/PowerCommScada/wiki/07-soe-recovery-zh-CN)

## UI 诊断顺序

先确认通道和来源属于当前运行代次，再看值、时标和品质。若是「上级没收到」，分开检查目标配置、出口就绪、通信状态和对端证据。若是「页面没更新」，检查授权范围、当前修订及订阅是否需要重建。不要只用一个绿色连接图标来判断全链路。

继续查：[采集与转发模块](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/modules/%E9%87%87%E9%9B%86%E4%B8%8E%E8%BD%AC%E5%8F%91.md) · [MMS 纳管契约](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/interfaces/IEC61850%E7%BA%B3%E7%AE%A1%E5%A5%91%E7%BA%A6.md) · [授权点目录及快照/订阅接口](https://github.com/tiredwind2945/PowerCommScada/blob/main/contracts/http/v1/runtime-data-browser.md) · [运行数据与业务规则](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/modules/%E8%BF%90%E8%A1%8C%E6%95%B0%E6%8D%AE%E4%B8%8E%E4%B8%9A%E5%8A%A1%E8%A7%84%E5%88%99.md)
