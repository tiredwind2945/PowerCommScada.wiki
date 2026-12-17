# 07 · Timed SOE and Reconnect

[Wiki home](https://github.com/tiredwind2945/PowerCommScada/wiki/Home) · [简体中文](https://github.com/tiredwind2945/PowerCommScada/wiki/07-soe-recovery-zh-CN) · [Data flow](https://github.com/tiredwind2945/PowerCommScada/wiki/02-data-flow)

[![Two-lane timeline: restore current values with general interrogation; only actual received SOE contributes to event history](https://raw.githubusercontent.com/tiredwind2945/PowerCommScada/main/docs/images/architecture/soe-recovery.en.webp)](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/architecture/soe-recovery.en.svg)

The figure uses a **device-to-Forward acquisition outage**. A healthy current value after reconnect does not establish continuous event history during the outage.

1. **Inspect the current value.** A general interrogation (GI) can read the device's current state. Check freshness and quality before treating it as current.
2. **Inspect the event record separately.** If the device sends buffered SOE and the receiver retains it, preserve the original source time as well as the receive time. A strictly older observation is not evidence of a newer live state. If replay cannot be verified, leave the gap unknown rather than constructing events from final values.
3. **Identify which link failed.** The acquisition link, the managed Forward-to-center connection, and the upstream IEC 104 session are distinct. A new upstream session does not automatically replay its missed history. A managed center can show evidence for particular replayed events when the retained records support it; that does not prove the entire window is complete.

[Isolated timed-SOE test](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/verification/独立IEC104带时标SOE与断线恢复-2026-12-17.md) · [Standalone SOE journal](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/interfaces/独立转发SOE历史与缺口诊断.md) · [Managed SOE diagnostics](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/interfaces/纳管SOE历史与缺口诊断.md)
