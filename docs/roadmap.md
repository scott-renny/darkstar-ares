# Roadmap

Deployment gate: class completed and Network+ earned. Hardware acquisition and testing remain unverified.

1. Verify all three candidate systems and required parts; confirm the role separation, resource requirements and OS inventory before commissioning and workload deployment.
2. Install independent Proxmox VE hosts; establish management and recovery.
3. Implement and test DARKSTAR-NET isolation.
4. Build minimum reusable guest templates and reset procedures.
5. Run one authorized detection-validation scenario and document evidence.
6. Integrate proven repeatable workflows with future DARKSTAR-AUTO-01; validate scoped access, failure handling and reset.
7. Add dashboard views only where measured need warrants them.

The October 2026 Cerberus-hosted plan is superseded. No cluster or mandatory lab sequence; dedicated target placement remains a design decision for the three candidate systems.

## Detection engineering extension (2026-12-14)

After existing deployment gates, prioritize Sigma rule evaluation and YARA file classification using benign synthetic fixtures and existing Wazuh/Suricata telemetry. Validate rule compatibility, false positives, evidence and reset; compare YARA-X only if useful. Evaluate MISP only when centralized IOC management is justified; OpenCTI is an alternative, Cortex conditional on an enrichment gap. No additional hosts or paid services required or approved.

ARTEX remains a defensive literature and governance research topic only; no acquisition, installation or autonomous execution approved. Study detection coverage using benign synthetic telemetry. Follow DARKSTAR-GRC software approval and isolation requirements.

## Additional assessment utilities (2026-12-14)

Metasploit Framework is a planned candidate for authorized isolated lab validation after existing deployment gates; check Kali inventory and licensing before selection. Nikto is conditional on a demonstrated web assessment gap beyond existing candidates. Ghidra remains an isolated analysis candidate; reconcile USB-02 staged inventory before acquiring another copy. No additional hosts or paid editions required.

## AI-assisted SOC validation (2026-12-17)

After the existing training, Network+ and isolation gates, reuse ARES-06/08/09 for a single detection-to-case capstone under the [DARKSTAR-LABS integration plan](https://github.com/scott-renny/darkstar-labs/blob/main/docs/ai-assisted-soc.md). Wazuh and Suricata remain authoritative; Sigma/YARA evaluation remains as previously planned. Use scoped synthetic or authorized isolated telemetry, deterministic parsing, optional local AI summaries and human verification. No autonomous remediation, trusted-network bridge, additional sensor platform, host or paid service. Document detection correctness, approval, failure, retest and reset; no deployment acceptance claimed.
