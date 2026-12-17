# 04 · Control, Authorization, and Failure Boundaries

[Wiki home](https://github.com/tiredwind2945/PowerCommScada/wiki/Home) · [简体中文](https://github.com/tiredwind2945/PowerCommScada/wiki/04-control-and-trust-zh-CN) · [Previous: Publication](https://github.com/tiredwind2945/PowerCommScada/wiki/03-publication) · [Next: Operations](https://github.com/tiredwind2945/PowerCommScada/wiki/05-operations-and-qa)

## Distinguish the entry points

| Entry point | Trust boundary |
| --- | --- |
| **Managed application for auxiliary and central** | An authenticated operator acts on a published target. Current permissions, separate approval, node capability, and equipment feedback are required for the validated workflow. Control is off by default. |
| **Managed Forward-to-center session** | A machine identity and project scope are verified independently of the Web user. A time-limited permission is bound to the command, its stage, and the current session. |
| **Upstream plaintext IEC 104 in auxiliary and central modes** | Forwards data to the upstream system; it does not accept control commands. Loading a command point inventory does not change that boundary. |

## From request to independent feedback

```mermaid
flowchart TD
    A["Operator selects a published target and action"] --> B["Validate identity, authorization, target, and current state"]
    B --> C["Separate approval"]
    C --> D["Validate execution-stage permission for Forward"]
    D --> E["Execute protocol action at the device"]
    E --> F["Protocol acknowledgment"]
    E -. "Independent observation" .-> G["Fresh status or measurement from the device"]
    F --> H["Wait for and verify outcome"]
    G --> H
```

- **Select-before-operate** separates preparation from execution. Selecting does not operate the equipment; each stage needs valid permission at that time.
- **Direct execution** skips protocol selection, not permission, independent approval, or feedback. Managed execution uses the negotiated session capability and does not switch modes automatically after a failure.
- Isolated IEC 104 validation covers **TI45 single commands** and **TI50 short-float setpoints**. Setpoint constraints include engineering units, allowable range, and step. A protocol acknowledgment is not a measurement or status readback.
- A timeout, disconnect, or unknown result does not make a retry safe. Check the original command and its persisted evidence. No automatic resend is inferred from an unknown outcome.

## Permissions and failure behavior

A point's primary ownership is distinct from a reference to it through an equipment slot. Reading, editing, exporting, commanding, and approving are separate permissions. Before dispatch, the managed path revalidates the current authorization as well as configuration revision, source generation, state, and expiry.

| Observation | Expected result |
| --- | --- |
| Node offline, capability unavailable, or source no longer valid | Action is unavailable; connectivity is not proof of a healthy device. |
| Positive protocol acknowledgment, but feedback has not matched | Continue to show that equipment feedback is pending. |
| Device outcome cannot be determined | Show unknown and look up the original command. |
| Upstream transport cannot authenticate a principal | Keep data forwarding separate; do not infer command identity from a source address or a self-declared identifier. |

[Isolated control validation](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/forward/acceptance/managed-iec104-control-ingress.md) · [Control contracts](https://github.com/tiredwind2945/PowerCommScada/blob/main/contracts/control/v1/README.md) · [Point ownership and scope](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/architecture/ADR-0007-设备主归属与可信范围授权.md)
