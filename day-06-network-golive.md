# Day 6 — Network Go-Live, Firewall Hardening & VPN

---

## Executive Summary

Day 6 was dedicated to completing all physical network connections, establishing live internet connectivity through the ISP, locking down security across the environment, and connecting all data centre components into a unified, operational system. All planned objectives were achieved.

---

## Activities Completed

### 1. Full Physical Network Cabling

All cable connections across the data centre were completed. Every device — switches, firewall, servers, and storage — is now physically connected in a clean, organised, and documented manner.

Each server was provisioned with **dual network connections** (link redundancy): if one link fails, the second takes over immediately with no service disruption.

### 2. All Three Network Switches — Fully Configured

All three switches are fully configured and operational. Login security has been enabled: physical access to a switch no longer grants access to its configuration — valid credentials are required.

### 3. Enterprise Firewall — Hardening Configuration

The firewall was configured to enterprise security standards.

| Security Control | Detail |
|---|---|
| Default admin account | Removed and replaced with named account |
| Password policy | Strong passwords enforced; 90-day expiry |
| Account lockout | Locks after 3 consecutive failed login attempts |
| Administrative access | Encrypted only (SSH/HTTPS — no plain text) |
| Idle session timeout | Automatic disconnection after inactivity period |

### 4. Live Internet Connectivity — Established

Internet connectivity was successfully established via the ISP physical connection. The firewall was configured to route traffic correctly through the uplink.

> **Note on connection speed:** The physical port operates at up to 1 Gbps at the hardware level. Actual usable bandwidth is determined by the subscribed ISP plan, not the port speed. The link was confirmed live, stable, and passing traffic correctly. Subscribed bandwidth will be confirmed separately with the ISP.

### 5. Dedicated Public IP Block — Registered and Active

The ISP provisioned a dedicated block of public IP addresses for the platform. These addresses are exclusively allocated to this environment and are now active on the firewall.

> IP addresses and domain names have been redacted from this reference document.

### 6. Secure Remote Access (SSL VPN) — Configured

SSL VPN configured and ready for all team members. Each user has a unique individual account — no shared credentials.

**Design decision:** Split-tunnel VPN. Only data centre traffic is routed through the secure tunnel; all other user traffic continues through the user's own internet connection. This prevents the VPN from degrading personal device performance.

Final remote access testing was pending DNS propagation (typically completes within a few hours — outside the team's control).

### 7. All Internal Networks Connected

All internal VLANs connected so that management systems, servers, and storage can communicate and be managed from a single point. The firewall serves as the central routing point for all internal traffic — the correct and most secure architecture.

### 8. Both Server Chassis — Health Verified

| Chassis | Health Status |
|---|---|
| Server Chassis 1 | ✅ Fully healthy — all indicators green, zero alarms |
| Server Chassis 2 | ⚠️ Disk fault on Slot 9 — two disks in error state |

The Slot 9 fault on Chassis 2 was escalated immediately. The affected slot was isolated from the rest of the environment — the fault is contained and not impacting other infrastructure. Investigation and resolution plan to follow.

### 9. Enterprise Storage Unit — Cabled and Ready

The SAN storage unit has been physically connected to the network. Configuration will be completed on Day 7.

---

## Outstanding Items Carried Into Day 7

| Item | Notes |
|---|---|
| Remote access VPN final test | Awaiting DNS propagation |
| SAN storage configuration | Unit powered on, cabled, and ready |
| Slot 9 disk fault (Chassis 2) | Isolated — investigation to follow |
| Core switch system clock | Minor admin correction required — no operational impact |

---

## Planned Activities — Day 7

- Complete and confirm remote access VPN testing for all staff
- Complete SAN storage configuration and integration
- Continue investigation of isolated Slot 9 fault
- Correct core switch system clock
- Begin gradual transition to remote management operations
- Complete documentation of all configurations

---

## Overall Progress Assessment

Day 6 delivered the full network go-live. The environment is now internet-connected, securely accessible remotely, and internally cohesive. All outstanding items are minor and carry no impact on current operational status.
