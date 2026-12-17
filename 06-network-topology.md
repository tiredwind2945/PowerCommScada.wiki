# 06 · Network Topology and Trust Boundaries

[Wiki home](https://github.com/tiredwind2945/PowerCommScada/wiki/Home) · [简体中文](https://github.com/tiredwind2945/PowerCommScada/wiki/06-network-topology-zh-CN) · [Architecture](https://github.com/tiredwind2945/PowerCommScada/wiki/01-architecture)

[![Network links: standalone Unix socket, managed mutual TLS, and field protocol data paths](https://raw.githubusercontent.com/tiredwind2945/PowerCommScada/main/docs/images/architecture/network.en.webp)](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/architecture/network.en.svg)

## How to read the links

| Link | What it carries | Boundary |
| --- | --- | --- |
| **Browser ↔ Web service** | Same-origin configuration, queries, and live subscriptions over HTTP / WebSocket, or HTTPS / WSS when Web TLS is enabled. | The browser never connects directly to field devices or databases. |
| **Local Web ↔ Forward** | Configuration, runtime status, and point data over a Unix socket. | Standalone installation only; the two processes are on the same machine. SQLite is local storage, not a separate network service. |
| **Forward ↔ SCADA Server** | Values, sequence of events (SOE), and runtime status go to the center; configuration and authorized control go to the node. | Forward initiates the mutually authenticated TLS connection. These are message directions on the managed link, not separate ports for each message type. |
| **Field devices ↔ Forward** | IEC 104 or IEC 61850 MMS field traffic. | The diagram shows the direction of acquisition data, not TCP initiator or the complete control/protocol exchange. |
| **Forward → upstream system** | IEC 104 output, including supported data mapped from MMS. | In managed modes the upstream plaintext IEC 104 interface is data-only. Authorized control is a separate path. |

A managed node can continue raw acquisition and forwarding with its active configuration if the center is unreachable. Central subscriptions can become stale; loss of the center does not authorize control. MySQL belongs to the managed SCADA instance and is not a field-facing interface.

This is a logical deployment diagram, not a port list or a site network plan. Use the [deployment guide](https://github.com/tiredwind2945/PowerCommScada/blob/main/packaging/product/ONE-CLICK.md) for installation and [Control and Trust](https://github.com/tiredwind2945/PowerCommScada/wiki/04-control-and-trust) for control behavior.
