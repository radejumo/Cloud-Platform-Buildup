# Day 3 — Network Switching & VMware Preparation

---

## Executive Summary

Day 3 focused on VMware platform recovery preparations, switch network configuration, and continued remediation of previously faulty hosts. Significant progress was achieved on the infrastructure layer, including configuration of the switching environment from core switch through Layer 1 and Layer 2 connectivity.

The existing vCenter management instance was found to be corrupted beyond recovery. A decision was taken to deploy a fresh vCenter instance. One of the two previously affected hosts has been successfully restored; the second host remains impacted by insufficient power intake.

---

## Activities Completed

### 1. Network Switch Configuration

| Task | Status |
|---|---|
| Core switch configuration | ✅ Complete |
| Layer 1 connectivity review and alignment | ✅ Complete |
| Layer 2 switching configuration | ✅ Complete |
| Network path prepared for VMware and firewall integration | ✅ Complete |

### 2. VMware Infrastructure Preparation

- ESXi host resources assessed
- Datastore availability reviewed
- Cluster readiness planning completed
- Existing vCenter examined for restoration possibility

### 3. vCenter Recovery Assessment

The existing vCenter management platform was examined for reuse. After detailed recovery attempts, the system was confirmed to be corrupted beyond practical restoration.

**Decision taken:** Deploy a fresh vCenter Server on the environment.

### 4. Host Recovery Progress

| Host | Status |
|---|---|
| Host 1 | ✅ Successfully restored and operational |
| Host 2 | ⚠️ Diagnosed with insufficient power intake — below required threshold |

---

## Deliverables Achieved

- Core switch, Layer 1, and Layer 2 network configuration completed
- VMware environment prepared for clean vCenter deployment
- One previously faulty host restored
- Infrastructure ready for firewall and management platform completion

---

## Current Status at Close of Day 3

| Component | Status |
|---|---|
| Switching environment | Configured |
| Majority of ESXi hosts | Available |
| Storage resources | Available |
| Host 2 | Pending hardware/power remediation |
| vCenter | Fresh deployment planned |
| Firewall | Awaiting configuration |

---

## Risks & Observations

| Risk | Notes |
|---|---|
| Legacy vCenter unrecoverable | Clean replacement path established |
| One host unavailable (power issue) | Hardware inspection required |
| Final management services depend on Day 4 completion | No blocking risk at this stage |

---

## Planned Activities — Day 4

- Deploy new vCenter Server
- Complete VMware management platform activation
- Configure enterprise firewall
- Continue remediation on affected host
- Proceed with internal network segmentation / VLAN activities

---

## Overall Progress Assessment

Day 3 delivered strong progress on core network infrastructure and host recovery. While the legacy vCenter could not be salvaged, a clear replacement path has been established, keeping the programme on course for the Day 4 management platform milestone.
