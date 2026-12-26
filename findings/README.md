---
description: "Work the Keystone findings queue: graded cryptographic weaknesses from networks, code and hosts, why each was raised, how to fix it, and the decisions taken on it."
tags: [Keystone, Findings]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Findings

A finding is a cryptographic weakness that a Posture Rule found in the evidence of a scan or an import. Each finding says why it was raised, how to fix it, and what was decided about it. Only fresh evidence can resolve a finding: you accept, suppress or ask for verification, but you never mark a finding fixed by hand.

Open **Assess & Comply**, then **Findings**.

| You want to | Read |
| --- | --- |
| Find the findings that matter now | [Work the queue](#work-the-queue) |
| See why a finding was raised and how to fix it | [Open a finding](#open-a-finding) |
| Read findings in source code | [Read code findings](#read-code-findings) |
| Read findings on hosts and their files | [Read host findings](#read-host-findings) |
| Accept, suppress or reopen a finding | [Decide a finding](decide-a-finding.md) |
| Hand a fix to another team | [Create a ticket for a finding](create-a-ticket.md) |
| Confirm a fix | [Verify a change](verify-a-change.md) |

## How a finding is worked

1. **Rule matches**: a Posture Rule matches the evidence of a scan or an import.
2. **Finding opens**: with why it was raised and how to fix it.
3. **Decide**: accept the risk, suppress it for a while, or create a ticket for the owner.
4. **Fix**: the owner fixes it and asks for verification.
5. **Resolved**: the next scan that sees the object resolves it.

## Work the queue

<figure><picture><source srcset="../.gitbook/assets/keystone-findings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-findings.webp" alt="The Findings queue on the Cryptographic tab with the search box, the Severity, Status, Post-quantum and Surface filters and one row per finding"></picture><figcaption><p>Findings</p></figcaption></figure>

1. **Hosts & Filesystems**, **Code** and **Cryptographic** split the queue by where the evidence came from: the files on a host, source code, or the network and the inventory.
2. **Severity** narrows the queue to **Critical**, **High**, **Medium** or **Low**. **Status**, beside it, keeps the findings in the decisions you pick.
3. **Post-quantum**: **Quantum-relevant** keeps the findings a quantum computer would make worse, such as a classical-only key exchange. **Other findings** keeps the weaknesses of today's cryptography, such as an RSA key under 2048 bits.
4. **Surface** keeps the findings from one kind of scan: **Network**, **Database**, **Repository**, **Filesystem**, **Operating system**, **Kubernetes**, **Cloud KMS**, **Secrets manager** or **Import**.
5. Select a finding to open it. See [Open a finding](#open-a-finding).

**Search findings** finds a finding by its title, rule, object or host.

| Column | Shows |
| --- | --- |
| **Finding** | What is wrong, such as **TLS 1.0 accepted**. |
| **Where** | The object the rule looked at: an endpoint, a certificate, a key or a protocol. |
| **IT asset** | The host or service that uses the object. See [IT Assets](../it-assets/README.md). |
| **Severity** | **Critical**, **High**, **Medium** or **Low**. |
| **Status** | The decision on the finding. See [Statuses](#statuses). |
| **Last seen** | When a scan last saw the weakness. |

## Open a finding

<figure><picture><source srcset="../.gitbook/assets/keystone-finding-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-finding-sheet.webp" alt="A finding open in its sheet with its severity, decision, concern and last seen, why it was raised, how to fix it, More actions and Create ticket"></picture><figcaption><p>A finding</p></figcaption></figure>

At the top, **Severity**, **Decision**, **Concerns** (**Post-quantum readiness** or **Today's cryptography**) and **Last seen**.

1. **Why this was raised**: what the rule objects to, the values it decided on, the crypto asset and the IT asset they were read from, and the rule. Select the crypto asset, the IT asset or the rule to open it.
2. **How to fix it**: the steps for this technology, and **Done when**, which says what a scan must see for the finding to resolve.
3. **More actions** holds the decisions and the links to the objects behind the finding. See [Decide a finding](decide-a-finding.md).
4. **Create ticket** hands the fix to the team that owns the system. See [Create a ticket for a finding](create-a-ticket.md).

Further down, **Evidence** lists every value the scanner reported about the object and where it was found, and **History** lists every event: when scans graded the finding again, and every decision with its reason.

## Read code findings

<figure><picture><source srcset="../.gitbook/assets/keystone-findings-code-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-findings-code.webp" alt="The Code tab of Findings with each weakness found in source code with its file, repository, severity and when it was found"></picture><figcaption><p>Code findings</p></figcaption></figure>

Select **Code**. Each row is a weakness found in source code.

1. **File**: the file and line.
2. **Repository**: the repository it was found in. See [Repositories](../repositories/README.md).
3. Select a finding to open the file at the line that raised it.

When a value is written in one place and used in another, **Way through the code** names each line it passes, also in other files. Select a line to open it. **Kind of file** says when the file is test code, generated code or the code of a library.

## Read host findings

<figure><picture><source srcset="../.gitbook/assets/keystone-findings-filesystem-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-findings-filesystem.webp" alt="The Hosts & Filesystems tab of Findings with each finding on a host with its file, host, severity and when it was found"></picture><figcaption><p>Host findings</p></figcaption></figure>

Select **Hosts & Filesystems**. Each row is a weakness found in a file on a host, such as a private key with weak protection.

1. **File**: the file, inside the directory that was scanned.
2. **Host**: the host the file is on. See [Filesystem](../filesystem/README.md).
3. Select a finding to open where it is, what was found and how to fix it.

## Statuses

| Status | Means |
| --- | --- |
| **Open** | In the queue, waiting for a fix or a decision. |
| **Awaiting verification** | Someone made a fix; the next scan that sees the object decides. |
| **Accepted** | The risk was accepted, with a recorded reason. |
| **Suppressed** | Out of the queue until a chosen date, then back. Suppression always ends. |
| **Resolved** | Fresh evidence no longer matches the rule. |

A rule speaks only of evidence an object has. A scan that did not observe a value cannot resolve a finding, and an object without the evidence a rule needs is not graded by that rule.

## Who can do what

| To | You need |
| --- | --- |
| See findings | `keystone_findings:read` |
| Accept, suppress, ask for verification, reopen, create tickets | `keystone_findings:manage` |
| Issue a replacement certificate from a finding | `keystone_clm:issue` |

See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **One or more findings changed. Keystone refreshed the current evidence; review it before deciding again.** | A scan or another person changed the finding while you were reading it. | Read the refreshed evidence and decide again. |
| **Revoke governed rule exceptions before changing their finding decisions.** | A scoped rule exception covers the finding. | Revoke the exception in [Posture Rules](../posture-rules/README.md#add-a-scoped-exception) first. |
| **This finding has to load before it can be changed.** | The sheet could not read the finding. | Select **Try again**, then decide. |
| The queue is empty on one tab | No scan of that kind has run, or the filters hide everything. | Select **Show all** in each filter, or run a scan. See [Run a scan](../scans/run-a-scan.md). |

## Next steps

- [Decide a finding](decide-a-finding.md)
- [Posture Rules](../posture-rules/README.md)
- [Crypto Assets](../crypto-assets/README.md)
