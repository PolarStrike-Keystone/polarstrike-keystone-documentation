---
description: "Understand Keystone findings: graded cryptographic weaknesses with the rule that fired, the observed evidence, the proposed fix, the post-quantum axis and the decision history."
tags: [Keystone, Findings]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Findings

A finding is a graded cryptographic weakness: a Posture Rule matched evidence observed on an asset. Each finding shows why it was raised, every retained evidence field, a technology-specific proposed fix, and the history of decisions. Only fresh evidence can resolve a finding; operators accept, suppress or request verification, but never mark a finding fixed by hand.

In the Keystone navigation, select **Assess & Comply** > **Findings** (`/console/keystone/findings`).

<figure><picture><source srcset="../.gitbook/assets/keystone-findings-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-findings.png" alt="Findings queue with finding, rule, posture, severity, status, post-quantum flag, proposed fix and last seen"></picture><figcaption><p>The findings queue after the first scans.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| Source tabs | **Cryptographic**, **Code**, **Hosts & Filesystems** (`/keystone/code-findings` and `/keystone/filesystem-findings` open the matching tab) |
| Columns | **Cryptographic**: **Finding**, **Where**, **IT asset**, **Severity**, **Status**, **Last seen**. **Code**: **Finding**, **File**, **Repository**, **Severity**, **Found**. **Hosts & Filesystems**: **Finding**, **File**, **Host**, **Severity**, **Found**. The rule, the detail and how to fix open in the finding's sheet |
| Queue actions | **Accept risk**, **Suppress**, **Request verification**, **Review scans** |
| Finding sheet | **Why this was raised** (what the rule objects to, the values that decided it, and where they were read), **How to fix it** (the steps, and when it is done), **Ticket**, **Current decision**, **Observed evidence**, **History**; actions **Create ticket**, **Reconcile ticket delivery**, **Issue a replacement certificate**, **Accept risk**, **Suppress**, **Request verification**, **Reopen**, **Review rule exceptions**, **Open crypto asset** |

The **Post-quantum** filter keeps findings on the post-quantum axis, for example Classical-only key exchange or No hybrid post-quantum key exchange. Classic-crypto findings, such as RSA key under 2048 bits or Certificate expired, feed the posture score.

A rule speaks only of evidence an object has. An object without it is **Not applicable**, and **Not determined** names the value that was not observed.

## States and badges

| Status | Meaning |
| --- | --- |
| `open` | In the queue |
| `accepted` | Risk accepted with a recorded reason |
| `suppressed` | Hidden until a chosen date (7, 30, 90 or 180 days); suppression always expires |
| `remediation_pending` | A fix was made and awaits verification by fresh evidence |
| `resolved` | Fresh evidence no longer matches the rule |

Severity is `critical`, `high`, `medium` or `low`.

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View findings | `keystone_findings:read` (**Keystone Findings Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Accept, suppress, request verification, reopen, create tickets | `keystone_findings:manage` (**Keystone Findings Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Issue a replacement certificate | `keystone_clm:issue` (**Keystone Certificates Issue**) | `super_admin`, `realm_owner`, `security_admin` |

## Tasks

- [Decide a finding](decide-a-finding.md)
- [Create a ticket for a finding](create-a-ticket.md)
- [Verify a change](verify-a-change.md)

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **One or more findings changed. Keystone refreshed the current evidence; review it before deciding again.** | New evidence or another operator changed the finding. | Review the refreshed evidence and decide again. |
| **Revoke governed rule exceptions before changing their finding decisions.** | A scoped rule exception covers the finding. | Revoke the exception in [Posture Rules](../posture-rules/README.md) first. |
| **This finding has to load before it can be changed.** | The sheet could not read the finding. | Select **Try again**, then change it. |

## Related

- [Posture Rules](../posture-rules/README.md)
- [Crypto Assets](../crypto-assets/README.md)
- [Working with other products](../working-with-other-products.md)
