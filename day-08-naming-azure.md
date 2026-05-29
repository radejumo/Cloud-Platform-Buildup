# Day 8 — Infrastructure Renaming & Azure Federation

---

## Executive Summary

Day 8 delivered meaningful progress across several fronts. Internal infrastructure renaming is complete and fully aligned with the agreed architecture standard. New cloud identity (Azure AD) provisioning was carried out successfully. Important groundwork was laid for linking the two Azure AD tenants together.

The VPN-to-server routing challenge — while not yet fully resolved — was significantly narrowed. The precise failure boundary has been isolated, and a comprehensive diagnostic approach is prepared for Day 9. NSX Manager deployment begins tomorrow, marking a significant milestone in the platform's software-defined networking journey.

---

## Activities Completed

### 1. Internal Infrastructure Renaming — Fully Complete

All internal infrastructure components have been renamed to the agreed convention. The `core.<domain>` standard is now adopted across all components. The `.local` naming convention has been retired entirely.

> **Note:** This is a foundational change, not cosmetic. Every future component will be added under this standard from day one.

### 2. Cloud Identity (Azure AD) — User Provisioning

On the new Azure AD tenant:
- New user accounts created for billing administration role
- Billing Administrator role correctly assigned with scoped permissions

### 3. Azure AD Tenant Federation — Invitation Process Initiated

To bridge the legacy Azure AD tenant with the new tenant, an external member invitation approach was implemented. This allows users to be brought across as **members** (not guests), giving them correct permissions and the ability to seamlessly switch between both directories.

Invitation links dispatched to all relevant parties. Access will be validated once accepted.

### 4. VPN Diagnostic Progress — Failure Boundary Precisely Identified

| Stage | Status |
|---|---|
| VPN connects to firewall | ✅ Working |
| VPN reaches core switch | ✅ Working (achieved today) |
| VPN reaches servers | ❌ Stops at core switch → server boundary |

**Validation performed:** A laptop connected directly to the core switch confirmed it could reach all servers without issue. This rules out a server-side problem and confirms the issue is specifically in how VPN-sourced traffic is handled as it crosses the core switch to the server segment.

The team has a precise target and a comprehensive diagnostic plan ready for Day 9.

---

## Plan for Day 9

Three clear priorities:

1. **VPN-to-server routing fix** — first order of business; expected resolution at start of day with immediate live testing
2. **NSX Manager deployment** — begins once VPN connectivity is confirmed; significant architecture milestone
3. **Slot 4 & 9 disk investigation** on Chassis 2 continues in parallel; Azure tenant invitation acceptances to be confirmed

---

## Overall Progress Assessment

Day 8 delivered strong progress on naming standards, identity management, and VPN diagnostic isolation. The environment is well-positioned for Day 9 completion of full end-to-end connectivity and the start of NSX deployment.
