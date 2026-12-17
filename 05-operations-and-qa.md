# 05 · Deployment, Operations, and Validation

[Wiki home](https://github.com/tiredwind2945/PowerCommScada/wiki/Home) · [简体中文](https://github.com/tiredwind2945/PowerCommScada/wiki/05-operations-and-qa-zh-CN) · [Previous: Control and Trust](https://github.com/tiredwind2945/PowerCommScada/wiki/04-control-and-trust)

## Choose the right starting point

- **Review the UI:** Start with the [screenshot tour](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/images/product/GALLERY.md) and [project guide](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/PROJECT-GUIDE.md). The development preview is a Chinese-language standalone forwarding prototype, not a live demo of all three modes. It does not connect to field devices or grant control access.
- **Build and test:** Use the CMake presets with the required Qt version and matching external PowerCommFramework. Use the npm dependency lock for the Web build. Some integration suites need isolated listeners, simulated devices, or a disposable MySQL database.
- **Deploy or maintain:** The [Linux installer](https://github.com/tiredwind2945/PowerCommScada/blob/main/packaging/product/ONE-CLICK.md) selects the mode and creates dedicated storage for a fresh instance. It **clears the destination directory**. Back up existing instances and use the separate in-place update procedure; do not reinstall to upgrade. Verify target package dependencies and readiness before using a release.

## Troubleshoot by symptom

| Symptom | First checks |
| --- | --- |
| A save succeeded, but field values still use the old configuration | Check the publication task, actual runtime revision, and first values. |
| Acquisition has values, but the upstream system does not | Check logical point mapping, destination address, output readiness, and receipt at the downstream consumer. |
| Forward keeps working, but the center's Web data is stale | Check the authenticated node session, data flow recovery, and snapshot. Raw forwarding and central subscriptions are separate paths. |
| The link has reconnected, but events appear to be missing | Review the retained event list and gap diagnosis. A reconnect or successful general interrogation proves neither recovery nor delivery of every event. |
| An acknowledgment arrived, but control is not marked complete | Check the independent feedback point, its source, time, and quality. Look up the original command rather than resending it. |

## Read the validation evidence

| Evidence | What was checked | What it does not establish |
| --- | --- | --- |
| Unit, contract, and browser tests | Parsing, state, authorization, or UI interaction within the stated fixture. | Field protocol interoperability. |
| Isolated IEC 104, TLS, and MySQL tests | Real protocol frames, simulated independent feedback, and database behavior. | Permission to command from the upstream plaintext link or readiness for field deployment. |
| [200,000-point restart](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/verification/独立转发20万点首值恢复-2026-12-17.md) and [burst tests](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/verification/独立转发突发过载隔离与保序-2026-12-17.md) | In the specified 40-channel Linux fixture, a receiver verified addresses, values, and quality; the burst test also checked the change stream separately from general interrogation. | Sustained 200,000 changes per second or a universal capacity guarantee. |
| [Timed SOE recovery](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/verification/独立IEC104带时标SOE与断线恢复-2026-12-17.md) and [managed history/reporting](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/verification/留史保留和报表联合验证-2026-12-17.md) | Isolated event ordering, current-value protection, and distinct history, report, and retention behavior. | Lossless recovery in all outages or retention duration on arbitrary hardware. |

Read the conditions, versions, and failure runs as well as the passing numbers. Input readiness, outbound model readiness, and verification at the receiver are separate measurements.

[Test entry points](https://github.com/tiredwind2945/PowerCommScada/blob/main/tests/README.md) · [Validation index](https://github.com/tiredwind2945/PowerCommScada/blob/main/docs/verification/README.md) · [Dependency locks](https://github.com/tiredwind2945/PowerCommScada/blob/main/packaging/dependencies/README.md)
