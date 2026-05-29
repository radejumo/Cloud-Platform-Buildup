# Day 11 — Root CA Establishment & Kubernetes Cluster Phase 1

---

## Executive Summary

Today focused on stabilising remote infrastructure operations, resolving remaining connectivity issues, advancing security architecture, and beginning the enterprise Kubernetes platform build. Two major milestones were achieved: establishment of the platform's Root Certificate Authority, and Phase 1 of the production Kubernetes cluster deployment.

---

## Activities Completed

### 1. Infrastructure Stability & Connectivity Improvements

| Improvement | Status |
|---|---|
| Internal DNS configuration corrected and standardised | ✅ |
| VPN connectivity restored and stabilised | ✅ |
| Full remote management access from office confirmed | ✅ |
| Physical network link issue on Chassis 2 resolved | ✅ |
| Internet access across all server networks verified | ✅ |

The engineering teams can now continue all deployment activities remotely without requiring constant physical presence at the data centre.

### 2. Root Certificate Authority — Established

A major security milestone achieved jointly between the Networking and Cybersecurity teams.

| Action | Status |
|---|---|
| Enterprise Root CA successfully established | ✅ |
| 4096-bit Root CA certificate generated and validated | ✅ |
| Dedicated offline Root CA virtual machine prepared | ✅ |
| Foundation prepared for VMware VMCA subordinate certificate integration | ✅ |

**Why this matters:**

The Root CA becomes the trust backbone for the entire platform:

```
Root CA (Offline VM)
└── VMCA Subordinate
    ├── vCenter SSL
    ├── ESXi certificates
    ├── NSX Manager certificates
    ├── AVI Load Balancer SSL
    └── VPN and MFA integration
```

This is a foundational step toward securing the environment to enterprise operational standards and preparing the cloud platform for customer-facing services.

### 3. Enterprise Kubernetes Cluster — Phase 1 Initiated

Phase 1 of the production Kubernetes cluster deployment on the main production infrastructure has begun. This moves the organisation from a limited development Kubernetes environment to a scalable, highly available, enterprise-grade container platform.

#### Cluster Design

| Component | Specification |
|---|---|
| Control plane nodes | 3 (HA) |
| Worker nodes | 3 |
| API endpoint | HA Virtual IP (kube-vip) |
| OS | Ubuntu 24.04 LTS |
| Kubernetes version | v1.30.x |
| Container runtime | containerd |
| CNI | Calico |
| Load balancer | MetalLB |
| Ingress | ingress-nginx |
| Certificate management | cert-manager |
| Monitoring | Prometheus stack |

#### Phase 1 Completed

| Action | Status |
|---|---|
| Master Kubernetes VM template built on VMware | ✅ |
| OS hardening and container runtime configuration | ✅ |
| Six production Kubernetes VMs cloned | ✅ |
| First control plane node fully configured and operational | ✅ |
| Cluster IP allocation and expansion ranges finalised | ✅ |
| Production networking configuration validated | ✅ |

#### Current Position

- Remaining five Kubernetes nodes are powered on and awaiting final hostname/IP assignment
- Cluster bootstrap and HA configuration scheduled for the next session

#### Strategic Importance

This Kubernetes deployment becomes the long-term cloud-native application platform for the organisation:

- Internal cloud services
- Future SaaS platforms
- Customer container workloads
- Monitoring platforms
- Automation services
- Kubernetes-based client deployments

> The existing development Kubernetes cluster remains operational and untouched during this process to ensure service continuity.

### 4. VMware & Virtualisation Progress

| Action | Status |
|---|---|
| Connectivity issues on affected hosts resolved | ✅ |
| Kubernetes-related VMs deployed and validated | ✅ |
| VMware infrastructure stable and accessible | ✅ |

---

## Next Actions

- Complete Kubernetes cluster bootstrap (remaining 5 nodes)
- Establish HA control plane
- NSX-T deployment
- vCloud Director configuration (post-NSX)
- Internal CA → VMCA subordinate integration
- MFA and SSO completion
- Monitoring and observability rollout

---

## Overall Progress Assessment

Day 11 delivered two major strategic milestones: a production-grade PKI foundation and the beginning of an enterprise Kubernetes platform. The infrastructure is rapidly maturing from recovery and foundation-laying into active service build-out.
