# 02 · Acquisition, Forwarding, and Live Data

[Wiki home](https://github.com/tiredwind2945/PowerCommScada/wiki/Home) · [简体中文](https://github.com/tiredwind2945/PowerCommScada/wiki/02-data-flow-zh-CN) · [Previous: Architecture](https://github.com/tiredwind2945/PowerCommScada/wiki/01-architecture) · [Next: Publication](https://github.com/tiredwind2945/PowerCommScada/wiki/03-publication)

## Follow a field point

For a current measurement, the project first defines a logical point and then binds a source to it. A forwarding mapping references that same point but has its own destination address. An HMI symbol also binds to the point, not to the spreadsheet row number, a guessed name match, or the upstream address.

| Item | What it identifies |
| --- | --- |
| Logical point | Stable project identity, type, and unit |
| Source binding | Node, acquisition channel, and protocol address providing the value |
| Forwarding mapping | Destination, output address, and sending policy |
| Revision, source generation, and session | The publication, running source incarnation, and connection associated with the observation |

IEC 104 configuration specifies the common address, information object address, and point type. IEC 61850 MMS acquisition supports report subscriptions and polling; SCL helps identify access points, reports, and data references. All three modes support both input protocols, with supported MMS values mapped to IEC 104 output. The point model carries available source timestamps, receive timestamps, and quality. An output protocol may not represent everything in that model.

[![Workflow chart: point-table import, source binding, and publication, then live display, IEC 104 forwarding, and managed history](https://raw.githubusercontent.com/tiredwind2945/PowerCommScada/main/docs/images/architecture/point-flow.en.webp)](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/architecture/point-flow.en.svg)

## Three ways to use the same observation

1. **Forwarding:** Forward sends according to the active mapping. Configured, ready to send, and confirmed at the receiver are separate milestones.
2. **Live display:** Managed Forward sends snapshots and deltas over mutual TLS. The center validates the session and published bindings before updating its live cache. The browser first reads an authorized snapshot, then subscribes. After loss of the subscription or a revision change, it starts from a new snapshot. Recovered older values are stale or awaiting synchronization.
3. **Events and history:** Sequence-of-events records have their own identity. Two events with the same value are not automatically duplicates. Auxiliary and central retain data under published policies, keeping alarm activation, recovery, and acknowledgment distinct. Standalone has a bounded local SOE journal rather than managed historical trends or reports.

```mermaid
flowchart TD
    B["Field observation: value, source, quality, time"] --> F["Forward runtime point model"]
    F --> A["Destination mapping and upstream forwarding"]
    F --> L["Local SOE journal in standalone mode"]
    F --> C["Managed ingress: snapshots, deltas, and events"]
    C --> R["SCADA live cache"]
    R --> W["Web: authorized snapshot and subscription"]
    C --> H["SOE processing"]
    R --> P["Project history policies and rule evaluation"]
    H --> M[("MySQL: events and business history")]
    P --> M
```

[SOE recovery timeline](https://github.com/tiredwind2945/PowerCommScada/wiki/07-soe-recovery)

## Where to look when data is missing

Check the active channel and source generation before inspecting values, timestamps, and quality. If an upstream system has no values, distinguish mapping, output readiness, connection state, and evidence at the receiver. If the browser has stopped updating, verify its scope and subscription. Reconnection and general interrogation can restore current values; neither establishes that every event during the outage was recovered.

[Acquisition and forwarding](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/modules/采集与转发.md) · [Managed MMS contract](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/interfaces/IEC61850纳管契约.md) · [Runtime catalog, snapshots and subscriptions](https://github.com/tiredwind2945/PowerCommScada/blob/main/contracts/http/v1/runtime-data-browser.md)
