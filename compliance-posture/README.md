---
description: "Read how the estate stands against compliance frameworks, open a framework's requirements, author your own framework, check post-quantum evidence and where evidence is collected, and export signed audit evidence."
tags: [Keystone, Compliance]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Compliance posture

Compliance posture maps the requirements of compliance frameworks, such as NIST SP 800-52r2 or PCI DSS, to Posture Rules. Every scan then gives each requirement a status backed by evidence, and each framework a score. Use it to prepare an audit and to see which requirements still fail.

A requirement is satisfied only when complete, fresh evidence shows it. An empty findings list is not enough: missing evidence leaves the requirement **Unknown**. Keystone reports how the evidence stands against a framework; it does not certify you.

| You want to | Read |
| --- | --- |
| See which frameworks pass and which fail | [Read the framework list](#read-the-framework-list) |
| See which requirements fail and why | [Open a framework](#open-a-framework) |
| Hand an auditor a signed package | [Export audit evidence](#export-audit-evidence) |
| Assess against your own baseline | [Author a framework](#author-a-framework) |
| Show progress toward post-quantum cryptography | [Check post-quantum evidence](#check-post-quantum-evidence) |
| Show where evidence was collected | [See where evidence is collected](#see-where-evidence-is-collected) |

Open **Overview**, then **Compliance posture**.

## Read the framework list

<figure><picture><source srcset="../.gitbook/assets/keystone-compliance-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-compliance.webp" alt="Compliance posture on the Frameworks tab with the requirement chart, the Source, Category and Status filters, Audit evidence, New framework and the framework table"></picture><figcaption><p>Compliance posture</p></figcaption></figure>

1. **Frameworks**, **Post-quantum** and **Evidence residency** are the three views of the page.
2. **Requirements by framework (count)** shows the frameworks with the most requirements left to satisfy. **Frameworks by status (count)** beside it shows how many frameworks are in each status.
3. **Source**, **Category** and **Status** narrow the table: built-in or your own frameworks, the kind of framework, and its status.
4. **Audit evidence** exports a signed package for an auditor. See [Export audit evidence](#export-audit-evidence).
5. **New framework** adds a framework of your own. See [Author a framework](#author-a-framework).
6. The framework name opens the framework. See [Open a framework](#open-a-framework).

| Column | Shows |
| --- | --- |
| **Framework** | The framework and the part of it Keystone assesses. |
| **Source** | **Built-in** for the frameworks Keystone ships, or your own. |
| **Authority** | Who publishes the framework, such as NIST or PCI SSC. |
| **Category** | For example **Classic cryptography**, **Post-quantum**, **Regulatory** or **Data at rest**. |
| **Score** | The assessment score, such as **0 of 100**. A framework whose evidence is incomplete reads **Not scored**: Keystone does not guess. |
| **Status** | See [Statuses](#statuses). |
| **Satisfied** | Requirements satisfied out of all requirements. |
| **Determinate** | The share of requirements the evidence decides either way. |

Keystone ships frameworks such as NIST SP 800-52r2, NIST SP 800-131A, PCI DSS v4.0.1, CNSA 2.0, FIPS 140-3, NSM-10, the EU Cyber Resilience Act and a data-at-rest encryption baseline.

## Open a framework

<figure><picture><source srcset="../.gitbook/assets/keystone-compliance-framework-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-compliance-framework.webp" alt="A compliance framework page with its status, authority, evaluation time, requirement counts, the assessment score, the Requirements, Sources and Assessment scopes list and the requirement table"></picture><figcaption><p>A framework</p></figcaption></figure>

1. The framework's status, here **Not satisfied**. See [Statuses](#statuses).
2. **Authority**, **Evaluated**, **Requirements** and **Determinate**: who publishes it, when Keystone last assessed it, how many requirements are satisfied and how much the evidence decides.
3. **Assessment scopes** and **Sources** are the other two views of the framework. **Requirements**, open here, lists each requirement.
4. **Status** narrows the requirements to the statuses you pick.
5. **Evidence**: the receipts button (such as **3 receipts**) opens the record of each scan that evaluated the requirement's rules. **Needed** means no scan has recorded evidence for it yet, and it lists what is missing, partial or stale.

Below the facts, **Assessment score** grades the framework out of 100, with the count of requirements in each status below the bar.

| Requirement column | Shows |
| --- | --- |
| **Status** | See [Statuses](#statuses). |
| **Violations** | How many open findings of the mapped rules break the requirement. |
| **Conditions (rules)** | The Posture Rules the requirement is mapped to. See [Posture Rules](../posture-rules/README.md). |
| **How to comply** | What to change so the requirement is met. |

**Sources** lists the publications the framework is based on, with their publisher, revision and review date. A source supports the assessment; it does not make it a certification.

**Assessment scopes** fixes exactly which assets and scan targets the framework is assessed on, for an audit that must not change while it runs. Select **Stage a version**, name it, choose the assets or targets, say whether facts such as federal use apply, and explain why the selection is complete. A different person then opens the staged version and activates it. Until a scope is active, the framework is assessed on the whole tenant.

## Export audit evidence

<figure><picture><source srcset="../.gitbook/assets/keystone-compliance-audit-evidence-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-compliance-audit-evidence.webp" alt="The Export audit evidence sheet with the From and To dates, the key file for the auditor and the Export evidence button"></picture><figcaption><p>Export audit evidence</p></figcaption></figure>

Select **Audit evidence** on the **Frameworks** tab.

1. **Period.** **From** and **To** limit the package to a period. Leave them empty for everything on record, up to 100,000 records.
2. **Export evidence** downloads the package: what was done in Keystone and the life of every scan in the period, chained so that a missing or changed record shows. The Control Plane signs every package with a key that it uses for nothing else.
3. **Download key file** gives you the file that proves the signature. Download it after the export. It counts for 90 days, and you can download a new one at any time.
4. **SHA-256 of the key file** shows after the download. Give it to the auditor on another way than the file, for example by phone, so nobody can exchange both.

Before an export, the Control Plane checks its own audit record. When the record does not pass, nothing is downloaded.

## Author a framework

<figure><picture><source srcset="../.gitbook/assets/keystone-compliance-new-framework-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-compliance-new-framework.webp" alt="The New compliance framework sheet with Name, Authority, Category and Description, the Authoritative sources section and Create framework"></picture><figcaption><p>A new framework</p></figcaption></figure>

Select **New framework** on the **Frameworks** tab.

1. **Framework.** **Name**, **Authority**, **Category** and **Description**: how the framework shows in the list.
2. **Authoritative sources.** The publications the framework is based on. Every category except **custom** needs at least one; a purely internal baseline may have none.
3. **Add source** records a publication: its version, its scope, its dates and its link.
4. **Create framework** saves it. It is assessed at once against the evidence Keystone holds.

Further down the sheet, **Requirements** lists what the framework asks for. Give each requirement a title and the Posture Rules it maps to. A requirement is decided only from complete, fresh evidence for every rule it maps to; missing evidence leaves it **Unknown**.

To change or delete a framework of your own, open it and use the actions at the top of its page. Built-in frameworks cannot be changed.

## Check post-quantum evidence

<figure><picture><source srcset="../.gitbook/assets/keystone-compliance-post-quantum-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-compliance-post-quantum.webp" alt="The Post-quantum tab with the Evidence, CNSA 2.0 and Federal civilian PQC migration list and the evidence table"></picture><figcaption><p>Post-quantum evidence</p></figcaption></figure>

1. **Evidence** and each post-quantum policy, such as **CNSA 2.0**. Select one to show it.
2. Each kind of evidence is one row. One kind never proves the next: a scanner that can offer a hybrid group does not mean a server chose one.

**Achieved** and the endpoint counts beside it say how many TLS endpoints show each kind of evidence, how many do not, and how many are not known.

| Evidence | Means |
| --- | --- |
| **Scanner provider capability** | The scanner could offer a hybrid post-quantum key exchange. |
| **Hybrid group offered** | The scanner offered a hybrid group to the endpoint. |
| **Hybrid group negotiated** | The endpoint chose the hybrid group. |
| **Implementation validation evidenced** | Separate proof that the module is validated. |
| **Exact selected-policy conformance** | Complete evidence meets the chosen policy. |

Each policy view lists its milestones by year, marked **Past**, **Now** or **Upcoming**, with what each requires and a link to the source.

## See where evidence is collected

<figure><picture><source srcset="../.gitbook/assets/keystone-compliance-residency-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-compliance-residency.webp" alt="The Evidence residency tab with the zones that have no region, Open scanner zones and each scanner zone with its region, kind and networks"></picture><figcaption><p>Evidence residency</p></figcaption></figure>

1. **Open scanner zones.** The banner counts the zones that have no region. The button opens [Scanning Fabric](../scanning-fabric/README.md#see-what-scanners-can-reach), where you set a zone's region.
2. **Region**: where the zone's scanners collect evidence. **No region declared** is a gap to close.
3. **Networks (CIDR)**: how many address ranges the zone covers.

| Column | Shows |
| --- | --- |
| **Region** | Where the zone collects evidence, or **No region declared**. |
| **Scanner zone** | The zone the scanners belong to. |
| **Kind** | **Public** or **Private**. |
| **Networks (CIDR)** | How many address ranges the zone covers. |

## Statuses

| Status | Means |
| --- | --- |
| **Satisfied** | Complete evidence shows the requirement is met. |
| **Not satisfied** | A mapped rule found a violation. |
| **Unknown** | The evidence is incomplete, so no result is claimed. |
| **Not applicable** | The requirement does not apply to what is assessed. |
| **Exception** | An approved rule exception covers it. |

## Who can do what

| To | You need |
| --- | --- |
| See compliance posture and frameworks | `keystone_targets:read` |
| Author, change and delete frameworks | `keystone_rules:manage` |
| Stage and activate an assessment scope | `keystone_rules:manage` |
| Export audit evidence | `keystone_targets:read` and `audit:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A framework reads **Not scored** | Some requirements have no complete evidence yet. | Scan the systems the requirements cover, then look again. |
| **No scanner zones** on **Evidence residency** | No zone exists yet. | Add a scanner. See [Scanning Fabric](../scanning-fabric/README.md). |
| A zone has no region | Nobody declared where it collects evidence. | Select **Open scanner zones** and set its region. |
| **The audit records do not pass their own check, so nothing was exported.** | Somebody changed the audit records in the database, or it was restored only in part. | Find out who can write to the database, and compare it with a backup. |
| **The period holds more than 100000 records.** | One package holds at most 100,000 records. | Choose a shorter period and export the next one after it. |
| **The start must come before the end** | **From** is later than **To**. | Correct the dates. |

## Next steps

- [Posture Rules](../posture-rules/README.md)
- [Post-quantum migration](../post-quantum-migration/README.md)
- [Reports](../reports/README.md)
