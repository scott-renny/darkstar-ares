# Automation design

**Automate repetition, not learning.** Future DARKSTAR-AUTO-01 is the planned central automation system for ARES. No separate ARES-CTRL physical system or custom controller platform is required. Manual workflows on MAIN-01 establish the baseline before automation; AUTO-01 deployment and tool selection remain pending.

## Planned responsibilities

- Provision approved VM templates and configure scenario-specific guests.
- Check authorization, capacity, isolation and telemetry before launch.
- Coordinate approved simulation modules and record outcomes.
- Collect scoped evidence, support remediation and retesting, and generate reports.
- Restore or destroy disposable guests and verify reset before another run.

Evaluate existing FOSS tools such as Ansible and supported Proxmox APIs when needed; no installation or selection is claimed. Use scoped service identities, management-only access and explicit approval for high-impact actions. Never bridge the lab to trusted networks. Emergency containment must remain available independently of AUTO-01.

## Scenario contract

Reuse the [scenario template](../scenarios/scenario-template.md): purpose, authorization, guests, resource budget, preflight, expected telemetry, approved steps, abort, evidence and verified reset. Keep automation understandable, reviewable and manually overridable. Failed isolation or reset blocks execution. No production credentials or personal data.

Store reviewed automation in this repository when implemented; runtime secrets and private inventories stay outside public Git. No custom API, state machine or dashboard is mandatory.
