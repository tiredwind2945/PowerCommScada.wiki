# PowerCommSCADA Architecture Wiki

**English** · [简体中文](https://github.com/tiredwind2945/PowerCommScada/wiki/Home-zh-CN)

[Project README](https://github.com/tiredwind2945/PowerCommScada/blob/main/README.md) · [中文 README](https://github.com/tiredwind2945/PowerCommScada/blob/main/README.zh-CN.md) · [Project guide](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/PROJECT-GUIDE.md) · [Screenshot tour](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/product/GALLERY.md)

PowerCommSCADA supports standalone acquisition and forwarding, substation auxiliary monitoring, and centralized monitoring and control. The three modes reuse one React application and shared point-maintenance pages. **Forward** handles field protocols and upstream forwarding. **SCADA Server** owns managed projects, authorization, subscriptions, and operational data. Both build on PowerCommFramework rather than duplicating its protocol stack.

## Start with a question

| Question | Chapter |
| --- | --- |
| What does each process own, and what do the three modes share? | [01 · Architecture and Component Boundaries](https://github.com/tiredwind2945/PowerCommScada/wiki/01-architecture) |
| How does a field point reach an upstream system, the browser, or historical storage? | [02 · Acquisition, Forwarding, and Live Data](https://github.com/tiredwind2945/PowerCommScada/wiki/02-data-flow) |
| Why are saved, published, and active configuration separate states? | [03 · Engineering Configuration and Publication](https://github.com/tiredwind2945/PowerCommScada/wiki/03-publication) |
| What distinguishes select-before-operate, direct execution, protocol acknowledgment, and equipment feedback? | [04 · Control, Authorization, and Failure Boundaries](https://github.com/tiredwind2945/PowerCommScada/wiki/04-control-and-trust) |
| How do I deploy it, troubleshoot it, and read the validation records? | [05 · Deployment, Operations, and Validation](https://github.com/tiredwind2945/PowerCommScada/wiki/05-operations-and-qa) |
| Which links are local, and which cross the network? | [06 · Network Topology](https://github.com/tiredwind2945/PowerCommScada/wiki/06-network-topology) |
| How do I tell live recovery apart from event replay after an outage? | [07 · Timed SOE and Reconnect](https://github.com/tiredwind2945/PowerCommScada/wiki/07-soe-recovery) |

## System at a glance

[![System architecture: shared React Web, local and managed services, and the Forward runtime](https://raw.githubusercontent.com/tiredwind2945/PowerCommScada/main/docs/images/architecture/architecture.en.webp)](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/architecture/architecture.en.svg)

### Network and communication paths

[![Network links: standalone Unix socket, managed mutual TLS, and field protocol data paths](https://raw.githubusercontent.com/tiredwind2945/PowerCommScada/main/docs/images/architecture/network.en.webp)](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/architecture/network.en.svg)

[Network topology and link details](https://github.com/tiredwind2945/PowerCommScada/wiki/06-network-topology)

All three modes can acquire IEC 104 and IEC 61850 MMS data and map supported MMS data to IEC 104. Native IEC 61850 forwarding is not implemented. In standalone mode, a local Web service manages Forward over a Unix socket, with configuration in SQLite. The managed mTLS path in the network diagram applies to auxiliary and central installations. Managed control uses the authenticated application; the upstream plaintext IEC 104 interface is **data-only**.

For a five-minute tour, start with the [screenshots](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/product/GALLERY.md), follow a point through the [data flow](https://github.com/tiredwind2945/PowerCommScada/wiki/02-data-flow), then look at [publication](https://github.com/tiredwind2945/PowerCommScada/wiki/03-publication) and the [validation records](https://github.com/tiredwind2945/PowerCommScada/wiki/05-operations-and-qa). An isolated result is not field acceptance.
