---
description: "Read Compliance posture: framework scores, requirement status mapped to Posture Rules, post-quantum evidence, evidence residency by scanner zone, and portable audit evidence."
tags: [Keystone, Compliance]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Compliance posture

Compliance posture maps framework requirements to Posture Rules, so every scan produces defensible evidence and a measurable score. A requirement is satisfied by complete evaluator receipts, not by an empty finding list. The view also shows where evidence was collected and exports signed audit evidence.

In the Keystone navigation, select **Overview** > **Compliance posture** (`/console/keystone/compliance`).

<figure><picture><source srcset="../.gitbook/assets/keystone-compliance-posture-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-compliance-posture.png" alt="Compliance posture with assessment scores by framework and requirement status"></picture><figcaption><p>Assessment scores by framework.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| **Assessment score by framework (out of 100)** | Determinate assessments only; unknown and incomplete frameworks are listed without a score |
| Requirements | **Requirement**, **Status**, **Violations**, **Conditions (rules)**, **How to comply**, **Evidence** |
| **Post-quantum evidence and migration** | Evidence for post-quantum requirements |
| **Cryptographic evidence residency** | Scanner zones and their declared region; unassigned zones are compliance gaps, not an implied default region |
| **Audit evidence** | On **Frameworks**: a sheet with **From**, **To** and **Signature policy** (**Require Trust signature** or **Deliberately unsigned**), then **Export evidence** |

Built-in framework catalog entries include **NIST SP 800-52r2 | TLS Configuration**, **BSI TR-02102 | Cryptographic Mechanisms**, **ANSSI-PA-079 | RGS Cryptographic Rules**, **CNSA 2.0 | NSS migration evidence**, **FIPS 140-3 | module-validation evidence** and **HIPAA Security Rule | Encryption**. You can author your own framework with **Name**, **Authority**, **Category**, **Description** and **Authoritative sources**.

## States and badges

| Status | Meaning |
| --- | --- |
| **Satisfied** | Complete evidence shows the requirement is met. |
| **Not Satisfied** | Mapped rules found violations. |
| **Unknown** | Evidence is incomplete; no score is claimed. |
| **Not Applicable** | The requirement does not apply to the scope. |
| **Exception** | A governed exception covers the requirement. |

A source mapping supports an assessment; it does not create a certification claim.

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Open the view | `keystone_targets:read` (**Keystone Targets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Author frameworks | `keystone_rules:manage` (**Keystone Rules Manage**) | `super_admin`, `realm_owner`, `security_admin` |

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **No scanner zones** | No zone declares a region. | Create a scanner zone and declare its region in [Scanning Fabric](../scanning-fabric/README.md). |
| **Audit export failed** | The shared audit chain, signing grant, key or signature could not be verified; export fails closed. | Fix the signing setup, or choose **Deliberately unsigned**, which the package records as a downgrade. |
| **The start must come before the end** | **From** is after **To**. | Correct the range. |

## Related

- [Posture Rules](../posture-rules/README.md)
- [Reports](../reports/README.md)
- [Scanning Fabric](../scanning-fabric/README.md)
