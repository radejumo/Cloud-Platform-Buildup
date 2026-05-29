# Day 7 — Remote Access Confirmation & Routing Diagnosis

---

## Executive Summary

Day 7 focused on confirming the remote access capability for all staff and resolving the routing challenge preventing remote staff from fully communicating with servers inside the data centre once connected via VPN. The VPN is working and staff can connect successfully from any location. The final piece — making the servers fully reachable once connected — remained partially unresolved and was prioritised for Day 8.

---

## Activities Completed

### 1. Remote Access VPN — Confirmed Working

The VPN was confirmed fully operational and accessible from outside the data centre. A test connection from a remote location reached the core firewall successfully through the secure tunnel. The connection is live, working, and stable.

### 2. DNS Configuration Issue — Identified and Resolved

During testing, the domain provider was found to be intercepting the VPN address before it could reach the firewall. The team identified the misconfiguration, corrected it, and the VPN address now points directly to the data centre without interference.

### 3. Legacy Office Configuration Removed from Firewall

During investigation, a legacy IP address from the firewall's previous deployment location (prior to data centre migration) was found to still be present in the running configuration. This residual configuration was interfering with traffic handling.

The team identified it through careful investigation, confirmed no active dependency, and removed it permanently. The firewall now runs entirely on data centre configurations.

### 4. Routing Architecture Strengthened

Several improvements were made to traffic flow between the firewall, switches, and servers. As a result, the firewall now correctly directs traffic and the core management network is reachable from outside via VPN.

### 5. SSL Architecture Guidance — Acknowledged

The team reviewed and formally acknowledged guidance from the architecture lead on the following SSL and naming decisions:

| Topic | Decision |
|---|---|
| Internal naming convention | `core.<domain>` standard adopted across all components — `.local` naming retired entirely |
| VPN certificate | Must be completely separate from internal infrastructure — public or dedicated intermediate cert |
| Wildcard certificate | Approved for launch; dedicated per-service certs planned as platform scales |
| Certificate lifecycle automation | Expiry alerts and full certificate inventory to be built into the monitoring framework from day one |
| API endpoint | Noted for dedicated treatment as platform scales |

---

## Current Challenge — Honest Status

VPN connectivity to the firewall: ✅ Working  
VPN connectivity to internal servers: ❌ Not yet resolved

**Diagnosis:**  
Traffic passing through VPN reaches the firewall and the core switch successfully. It stops at the boundary between the core switch and the servers. Direct LAN connectivity to the servers was confirmed working (a laptop connected directly to the core switch could reach all servers without issue), ruling out a server-side problem.

The obstacle is specifically in how traffic arriving via VPN is handled as it passes through the core switch routing layer. The exact failure point is identified. The fix is ready and scheduled for the start of Day 8.

---

## Plan for Day 8

1. **VPN-to-server routing fix** — first priority, expected resolution within first hour
2. Update all internal naming to align with architecture guidance
3. Begin SSL certificate procurement process
4. Continue Slot 9 disk investigation on Chassis 2

---

## Overall Progress Assessment

Day 7 confirmed the VPN is genuinely operational and identified the precise routing gap remaining. The environment is at the doorstep of full end-to-end connectivity, with a clear and well-understood fix ready for Day 8.
