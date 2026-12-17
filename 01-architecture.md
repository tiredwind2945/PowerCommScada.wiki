# 01 · Architecture and Component Boundaries

[Wiki home](https://github.com/tiredwind2945/PowerCommScada/wiki/Home) · [简体中文](https://github.com/tiredwind2945/PowerCommScada/wiki/01-architecture-zh-CN) · [Next: Data Flow](https://github.com/tiredwind2945/PowerCommScada/wiki/02-data-flow)

[![System architecture: shared React Web, local and managed services, and the Forward runtime](https://raw.githubusercontent.com/tiredwind2945/PowerCommScada/main/docs/images/architecture/architecture.en.webp)](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/architecture/architecture.en.svg)

[Network topology and link details](https://github.com/tiredwind2945/PowerCommScada/wiki/06-network-topology)

## Process boundaries

| Component | Owns | Does not own |
| --- | --- | --- |
| **Forward** | Acquisition channels, field observations, point mapping, and upstream forwarding. Managed nodes hold active runtime configuration and their own queues. | The central business database or application-user authorization. |
| **SCADA Server** | Project revisions, node trust, authorization, and services for live data, history, sequence of events (SOE), alarms, reports, and control. | Direct device polling. An HTTP success does not prove that equipment acted. |
| **React Web** | Engineering and operations workflows. Modules are selected by installation mode and permissions. Views load a snapshot before subscribing to changes. | Device or database connections, or decisions about whether an action is authorized. |
| **PowerCommFramework** | Protocol libraries and acquisition/forwarding orchestration. A matching version is required for builds and delivery. | It is not a standalone proxy process in this topology. |

One Forward node owns each acquisition source. The point table, operating screens, and other consumers share its observations rather than opening their own connections to the same device. If a physical channel is replaced, explicit source identities and configuration must be revalidated; names alone cannot establish the new mapping.

## Deployment by mode

- **Standalone acquisition and forwarding:** A local Web service manages Forward over a Unix socket. SQLite holds configuration. Operators can inspect live data, communications diagnostics, and a bounded local SOE journal. This mode does not provide the managed alarm engine, long-term historian, or reports.
- **Substation auxiliary monitoring:** A managed SCADA project is authoritative. Station areas, floors, equipment, and alarms share an equipment directory. The setup workflow imports point tables and PDF floor plans; detected equipment locations must be reviewed.
- **Centralized monitoring and control:** Uses the same managed acquisition, forwarding, and live services. Published HMI diagrams bind symbols to logical points. Views subscribe in the current authorization scope. Auxiliary and central both use instance-specific MySQL for managed business data.

The mode is selected at installation, not at login. Forward may also use SQLite for local facilities such as queues.

## Where this lives in the source

| Path | What to find |
| --- | --- |
| [server/app](https://github.com/tiredwind2945/PowerCommScada/tree/main/server/app) | Host composition and HTTP/WebSocket entry points |
| [server/forward](https://github.com/tiredwind2945/PowerCommScada/tree/main/server/forward) | Forward process, runtime model, queues, and device protocol execution |
| [server/integration/forward](https://github.com/tiredwind2945/PowerCommScada/tree/main/server/integration/forward) | Center-side sessions, validation, data ingress, and configuration exchange |
| [server/project](https://github.com/tiredwind2945/PowerCommScada/tree/main/server/project) and [server/control](https://github.com/tiredwind2945/PowerCommScada/tree/main/server/control) | Project revisions, publication, and the command lifecycle |
| [server/persistence](https://github.com/tiredwind2945/PowerCommScada/tree/main/server/persistence) | Repositories and database adapters |
| [web](https://github.com/tiredwind2945/PowerCommScada/tree/main/web) and [contracts](https://github.com/tiredwind2945/PowerCommScada/tree/main/contracts) | Shared Web workspaces and versioned interfaces |

Forward can keep collecting and forwarding raw data with its active configuration if the center is unavailable. That independence does **not** make central computations or control authorization available offline. The center owns the published managed revision; each node reports its actual running revision. A shared UI does not erase differences in capabilities or permissions.

[Architecture views and dependencies](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/architecture/架构视图.md) · [Managed deployment decision](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/architecture/ADR-0009-统一管理入口与纳管采集部署.md)
