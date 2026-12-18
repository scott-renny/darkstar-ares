# Automation design

**Automate repetition, not learning.** Future DARKSTAR-AUTO-01 is the planned central automation system for ARES. No separate ARES-CTRL physical system or custom controller platform is required. Manual workflows on MAIN-01 establish the baseline before automation; AUTO-01 deployment remains pending; [Kestra Core OSS is selected](https://github.com/scott-renny/darkstar-labs/blob/main/docs/automation-platform.md) for greenfield orchestration after commissioning and acceptance.

## Planned responsibilities

- Provision approved VM templates and configure scenario-specific guests.
- Check authorization, capacity, isolation and telemetry before launch.
- Coordinate approved simulation modules and record outcomes.
- Collect scoped evidence, support remediation and retesting, and generate reports.
- Restore or destroy disposable guests and verify reset before another run.

Use Ansible and supported Proxmox APIs where appropriate; Kestra orchestrates only authorized, validated workflows. No deployment or practical acceptance is claimed. Use scoped service identities, management-only access and explicit approval for high-impact actions. Never bridge the lab to trusted networks. Emergency containment must remain available independently of AUTO-01.

## Scenario contract

Reuse the [scenario template](../scenarios/scenario-template.md): purpose, authorization, guests, resource budget, preflight, expected telemetry, approved steps, abort, evidence and verified reset. Keep automation understandable, reviewable and manually overridable. Failed isolation or reset blocks execution. No production credentials or personal data.

Store reviewed range automation implementation in this repository when implemented; [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs/blob/main/docs/lab-catalogue.md) owns exercise definitions, procedures, validation and sanitized lab evidence; runtime secrets and private inventories stay outside public Git. No custom API, state machine or dashboard is mandatory.
