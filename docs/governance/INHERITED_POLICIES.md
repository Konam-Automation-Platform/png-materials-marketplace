# Inherited KONAM and KAP Policies

**Project:** PNG Materials Marketplace  
**Repository:** https://github.com/Konam-Automation-Platform/png-materials-marketplace  
**Parent structure:** Konam Automation Platform (KAP)  
**Project status:** Paused / on hold for later resumption; do not infer current deployment or active delivery.

This file records the policy inheritance chain. Parent repositories remain authoritative; this file does not duplicate their policy text or grant execution authority.

## Governance hierarchy

Applicable law, binding contracts and legal instruments take precedence where required, followed by KONAM parent governance, KAP structure governance and project-level implementation. Lower levels may add stricter controls but must not weaken higher-level requirements. Pause and escalate conflicts or uncertain authority.

## KONAM parent policies

| Policy ID | Authoritative source |
|---|---|
| KONAM-CHARTER-001 | [Group Charter](https://github.com/Konam-Solutions/konam/blob/main/governance/GROUP_CHARTER.md) |
| KONAM-POL-001 | [Global Principles](https://github.com/Konam-Solutions/konam/blob/main/governance/GLOBAL_PRINCIPLES.md) |
| KONAM-GOV-002 | [Policy Inheritance Model](https://github.com/Konam-Solutions/konam/blob/main/governance/POLICY_INHERITANCE_MODEL.md) |
| KONAM-POL-002 | [Group Governance Policy](https://github.com/Konam-Solutions/konam/blob/main/governance/GROUP_GOVERNANCE_POLICY.md) |
| KONAM-GOV-003 | [Delegation and Authority](https://github.com/Konam-Solutions/konam/blob/main/governance/DELEGATION_AND_AUTHORITY.md) |
| Register | [KONAM Policy Register](https://github.com/Konam-Solutions/konam/blob/main/governance/POLICY_REGISTER.md) |

## KAP structure policies

- [KAP Structure Governance](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/STRUCTURE_GOVERNANCE.md)
- [KAP Inherited Policies](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/INHERITED_POLICIES.md)

## Project-specific implementation

- **Purpose:** Marketplace connecting people and organizations in Papua New Guinea with providers of goods and services, initially building materials.
- **Scope:** Existing product marketplace foundation and roadmap, including provider listings, public catalogue and future enquiries/quotations/orders. Payment integrations remain deferred pending PNG suitability and explicit approval.
- **Data:** User accounts, provider identity and profiles, listings, product/service details, enquiries and operational records. Minimize personal data and protect provider/admin functions.
- **Controls:** No integrated payments or financial commitments until explicitly approved. Preserve role-based access, moderation and RLS/default-deny safeguards. Do not resume production migrations, deployment or paid services solely because governance documents are merged. Treat paused status as controlling until the owner explicitly resumes work.
- **Dependencies:** Depends on its existing Supabase backend, hosting and marketplace architecture. Verify live project/deployment status before any operational change; governance documentation alone does not reactivate it.

## Maintenance and exceptions

Review these references when parent policies change. Record the versions reviewed and local evidence in `PROJECT_GOVERNANCE.md`. A project cannot waive law or higher-level policy. Exceptions require documented scope, rationale, risk treatment, compensating controls, authorized approval, expiry and review.

## Unassigned matters

Project owner, formal approval roles, standing agent permission level, financial thresholds and review cadence remain unassigned unless separately approved and recorded. Do not infer them from repository access or this document.


## KAP structure policies

This project also inherits the following KAP structure-level governance documents:

| Policy ID | Version | Authoritative source |
|---|---:|---|
| KAP-GOV-001 | 1.0 | [KAP Inherited Policies](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/INHERITED_POLICIES.md) |
| KAP-GOV-002 | 1.0 | [KAP Structure Governance](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/STRUCTURE_GOVERNANCE.md) |
