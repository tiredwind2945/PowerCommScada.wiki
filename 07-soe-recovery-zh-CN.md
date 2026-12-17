# 07 · SOE 断线与恢复

[中文 Wiki 首页](https://github.com/tiredwind2945/PowerCommScada/wiki/Home-zh-CN) · [English](https://github.com/tiredwind2945/PowerCommScada/wiki/07-soe-recovery) · [采集与数据流](https://github.com/tiredwind2945/PowerCommScada/wiki/02-data-flow-zh-CN)

[![双轨恢复时间线：总召恢复现值，SOE 历史以实收留存为准](https://raw.githubusercontent.com/tiredwind2945/PowerCommScada/main/docs/images/architecture/soe-recovery.zh-CN.webp)](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/architecture/soe-recovery.zh-CN.svg)

图以**装置到 Forward 的采集链路断开**为例。重连后现值正常，不代表断线窗口内的事件已经完整。

1. **先看现值。** 总召读取设备当前状态，结合品质和新鲜度判断能否作为当前值。
2. **再单独核对事件。** 装置确实补发、系统确实留存的事件，保留设备时标和采集接收时间。确认较旧的事件不能充作更新的现值。没有补传证据的区间保留为未知，不能按最终状态反推变位。
3. **区分断开的是哪条链路。** 采集链路、纳管节点到中心，以及 IEC 104 上级会话是不同链路。上级的新会话不会自动回放漏收历史；纳管中心可根据对应记录展示单条补传入库证据，但不能据此宣称整个区间补齐。

[带时标 SOE 隔离试验](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/verification/独立IEC104带时标SOE与断线恢复-2026-12-17.md) · [独立 SOE 日志](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/interfaces/独立转发SOE历史与缺口诊断.md) · [纳管 SOE 缺口诊断](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/interfaces/纳管SOE历史与缺口诊断.md)
