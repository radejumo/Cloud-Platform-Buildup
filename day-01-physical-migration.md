# Day 1 — Physical Migration & Initial Setup

**Location:** Primary Data Centre (DC-01)

---

## Executive Summary

Day 1 focused on the physical migration of equipment to the colocation data centre and commencement of infrastructure setup. Major progress was achieved with successful rack mounting, power connection, and initial hardware deployment. Remediation work also began on replacing legacy cabling to ensure a cleaner and more reliable deployment environment.

---

## Activities Completed

### 1. Equipment Migration & Installation

The following equipment was transported to the data centre and installed in the rack:

- 2 × Blade Server Chassis
- 3 × Network Switches
- 1 × Enterprise Firewall
- 1 × Backup Server

### 2. Rack Mounting & Power Connectivity

Completed physical installation and redundant power connections for all deployed systems.

### 3. Cabling Improvement Works

Began replacement of legacy cabling infrastructure with new structured cabling across the entire rack. This improves cable management, stability, and long-term maintenance.

### 4. Initial Hardware Health Check

A preliminary health check was carried out on the newly transported blade server chassis. Two host blades reported minor health alerts. Initial troubleshooting was performed; the issue was not assessed as critical. Further validation planned for Day 2.

---

## Operational Constraints Identified

On arrival at the data centre, facility management advised that while new equipment can be brought in, no existing hardware can be removed until outstanding contractual obligations are cleared.

Affected legacy items retained at the facility:
- 1 × APC Switch
- 1 × Legacy L2 Switch
- 1 × Previous-generation Firewall
- 1 × Network Operations Centre Switch

This may affect asset recovery timelines and will require administrative resolution.

---

## Current Status at Close of Day 1

**Powered and installed in rack:**
- 2 × Blade Server Chassis
- 3 × Network Switches
- 1 × Enterprise Firewall
- 1 × Backup Server

---

## Risks & Observations

| Risk | Status |
|---|---|
| Minor host health alerts on one blade chassis | Under observation |
| Cabling replacement ongoing | May extend into Day 2 |
| Legacy asset removal blocked by admin | Requires administrative resolution |

---

## Planned Activities — Day 2

- Complete remaining cabling works
- Continue hardware diagnostics on flagged hosts
- Begin controlled power-on validation
- Start ESXi, storage, and network state assessment
- Proceed with access control and forensic review phase

---

## Overall Progress Assessment

Day 1 achieved successful physical deployment and readiness of core hardware infrastructure. The environment is positioned for controlled validation and recovery operations beginning Day 2.
