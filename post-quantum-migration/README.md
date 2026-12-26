---
description: "Plan the move to post-quantum cryptography: what to move first, key establishment against signatures, severity, planning horizon, what has to move together, and the migration order."
tags: [Keystone, Post-quantum, Overview]
publishedAt: "2026-12-02"
updatedAt: "2026-12-24"
---

# Post-quantum migration

Post-quantum migration orders the work of moving the estate to post-quantum cryptography. Every open quantum-relevant finding linked to a crypto asset becomes a migration object: key establishment, which protects confidentiality against data recorded now and decrypted later, or a signature, which protects identity.

Open **Overview**, then **Post-quantum migration**.

## Read the dashboard

<figure><picture><source srcset="../.gitbook/assets/keystone-pq-migration-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-pq-migration.webp" alt="The Post-quantum migration page with migration objects by next stage, kind, severity and planning horizon, and the shared boundaries"></picture><figcaption><p>Post-quantum migration</p></figcaption></figure>

1. **Export** downloads the page as a PDF, the migration plan as JSON, or the other Keystone exports. See [Reports](../reports/README.md#export-a-page-or-the-data).
2. **Migration objects by next stage (count)**: what each object needs next. Evidence comes first, then confidentiality, then authenticity. See [Stages](#stages).
3. **Migration objects by kind (count)**: key establishment, signatures, and objects Keystone could not classify yet. **Findings** opens the findings queue.
4. **Migration objects by severity (count)**: the severity of the worst finding behind each object.
5. **Migration objects by planning horizon (count)**: how long the protected data must stay secret, or how long the certificate stays valid. The shorter the horizon, the sooner the object must move.
6. **Shared boundaries**: objects on the same IT asset, which have to move together. Each line names the object that goes first, the one that follows, and the IT assets they share. Key establishment goes first.

A scan offers every endpoint the three hybrid key exchanges of TLS 1.3: X25519 with ML-KEM-768, P-256 with ML-KEM-768 and P-384 with ML-KEM-1024. An endpoint is reported as having no hybrid key exchange only when all three were offered and it chose none. Otherwise the check reads **Not determined**. The connection of a TLS endpoint in [Crypto Assets](../crypto-assets/README.md) shows what the scan offered.

An unknown is work to resolve, not a safe default. An object whose evidence is incomplete stays at **Evidence required** until a scan reads what is missing.

## Work through the migration order

<figure><picture><source srcset="../.gitbook/assets/keystone-pq-migration-order-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-pq-migration-order.webp" alt="The Migration order table with the Next stage, Migration object and Severity filters, Planning assumptions and one row per migration object"></picture><figcaption><p>Migration order</p></figcaption></figure>

Scroll down to **Migration order**.

1. **Next stage** narrows the table to the objects at the stages you pick.
2. **Migration object** narrows it to key establishment, signatures or objects not classified.
3. **Severity** narrows it to the severities you pick.
4. **Planning assumptions** lists how the order is decided and which evidence rules apply.
5. The crypto asset opens the asset in [Crypto Assets](../crypto-assets/README.md), with the findings that made it a migration object.

**Search migration objects** finds an object by its asset, its fingerprint or its finding. The search and the filters look at the whole plan, and **Order** stays the place in the whole plan.

| Column | Shows |
| --- | --- |
| **Order** | The place in the migration order: #1 moves first. |
| **Migration object** | **Key establishment**, **Signature** or **Not classified**. |
| **Crypto asset** | The endpoint, certificate or key to change. |
| **Severity** | The worst open finding behind the object. |
| **Next stage** | What the object needs next. See [Stages](#stages). |
| **Horizon** | How many days the protected data must stay secret or the certificate stays valid, or **Not known**. |
| **Protected assets** | How many IT assets depend on the object. |

## Stages

| Next stage | Means |
| --- | --- |
| **Evidence required** | The evidence is incomplete. Scan again, or record how long the data must stay secret, before planning the change. |
| **Confidentiality transition** | Move the key establishment to a hybrid or post-quantum exchange. |
| **Authenticity transition** | Move the signature and its certificate to a post-quantum algorithm. |

The same plan can be generated and kept as a report, or produced on a schedule. See [Generate a report](../reports/generate-a-report.md).

## Who can do what

| To | You need |
| --- | --- |
| See the dashboard | `keystone_reports:read` |
| Open the findings and crypto assets behind it | `keystone_findings:read`, `keystone_assets:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Nothing to migrate** | No open quantum-relevant finding is linked to the current inventory. | Scan more of the estate, or check that post-quantum rules are on in [Posture Rules](../posture-rules/README.md). |
| **No two objects share an IT asset.** | Each object is on its own IT asset, so nothing has to move together. | Nothing to do. |
| **These are the first** objects **of the order** under **Shared boundaries** | The plan holds more objects than the page shows at once. | Download the migration plan as JSON with **Export**. It holds every object. |
| Most objects at **Evidence required** | Scans have not read enough to classify them. | Run the scans again with post-quantum checks. See [Run a scan](../scans/run-a-scan.md). |

## Next steps

- [Findings](../findings/README.md)
- [Compliance posture](../compliance-posture/README.md#check-post-quantum-evidence)
- [Generate a report](../reports/generate-a-report.md)
