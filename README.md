# DARKSTAR-ARES

### Automated, isolated cybersecurity engineering range

Part of [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs) within DARKSTAR SYSTEMS.

**Status: planned — deployment deferred until class completion and Network+ certification.**

ARES is designed around two enterprise-class Lenovo ThinkCentre M900 Tiny mini PCs running independent, headless Proxmox VE hypervisors. Instead of purchasing separate physical machines for each operating system, reusable virtual machines provide flexible attack, defense and target environments. A future automation host will provide centralized automation for repeatable, authorized exercises; [Kestra Core OSS is selected](https://github.com/scott-renny/darkstar-labs/blob/main/docs/automation-platform.md), pending commissioning and practical validation. Planned AI SOC reporting does not remove ARES isolation or training gates.

| Role | Planned responsibility |
|---|---|
| Operator environment | Kali Linux and exercise-specific operator VMs |
| Defender and target environment | Rocky Linux, Windows Server, Windows clients and disposable target VMs |
| Automation host (planned) | Centralized provisioning, validation, evidence collection and reset automation |
| Engineering workstation | Trusted engineering and administration workstation |
| Network controls | Segmentation and controlled access |

The i7-6700T mini PCs are candidates; 32 GB DDR4 and a new 1 TB SSD per host were earlier planning targets, not mandatory upgrades. Verify the as-found hardware and use existing capacity where adequate; right-size any new storage to the validated need and avoid used replacement drives. Acquisition and functionality remain unconfirmed. No cluster, permanent unused guest fleet or separate physical machine per OS.

## Exercise lifecycle

Authorize and provision → validate isolation and telemetry → establish baseline → simulate → evaluate and remediate → retest → report → reset and verify.

Automation will support repeatability, not replace operator judgment. Start with manual validation, then automate proven workflows through the dedicated automation host. Use free and open-source infrastructure tooling; Windows guests require appropriate licensing and approved learning scope.


## Planned exercise lifecycle

```mermaid
flowchart TD
    A[Authorize and provision] --> B{Isolation and telemetry verified?}
    B -->|No| C[Stop and resolve]
    B -->|Yes| D[Establish baseline]
    D --> E[Authorized simulation]
    E --> F[Evaluate and remediate]
    F --> G[Retest]
    G --> H[Report]
    H --> I[Reset and verify]
```

Design only; range deployment remains deferred. Source: [range roadmap](docs/roadmap.md).

## Engineering records

[Architecture](docs/architecture.md) · [Hardware](docs/hardware.md) · [VM inventory](docs/vm-inventory.md) · [Automation](docs/automation.md) · [Network security](docs/network-security.md) · [Roadmap](docs/roadmap.md) · [Dashboard concept](docs/dashboard.md)

[Scenarios](scenarios/README.md) · [Playbooks](playbooks/README.md) · [Runbooks](runbooks/README.md) · [Reporting](reports/README.md) · [Security](SECURITY.md) · [License](LICENSE)

Lab definitions, procedures, validation and sanitized lab evidence are maintained in [DARKSTAR-LABS: ARES catalogue](https://github.com/scott-renny/darkstar-labs/blob/main/docs/lab-catalogue.md#identity-and-adversary-validation--ares). This repository retains the range design, scenario implementation contracts, operator runbooks and configuration. The December 3 design supersedes the earlier workstation-hosted range design. No deployment or live acceptance is claimed. Only authorized isolated exercises, synthetic data and sanitized public evidence.
