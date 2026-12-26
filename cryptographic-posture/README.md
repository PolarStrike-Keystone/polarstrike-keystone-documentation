---
description: "Read the Keystone Overview: the row of figures, the posture score, quantum readiness, open findings, the inventory, the most exploitable objects, the risk heatmap and the trends."
tags: [Keystone, Posture]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Cryptographic posture

Cryptographic posture is the Keystone home page. It shows how much was measured, two scores, the open findings behind them, where they concentrate and how the scores have moved, so you know where to start each day.

Open **Overview**, then **Cryptographic posture**.

| You want to | Read |
| --- | --- |
| Read the scores and the figures above them | [Read the scores](#read-the-scores) |
| See which hosts, databases or repositories carry the risk | [Find where the risk is](#find-where-the-risk-is) |
| See how the estate is spread by protocol, key and library | [Read the distributions](#read-the-distributions) |
| Take the page or the data elsewhere | [Export](#export) |

## Read the scores

<figure><picture><source srcset="../.gitbook/assets/keystone-overview-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-overview.webp" alt="The Keystone Overview with Export, the row of figures, the posture score, quantum readiness, open findings by severity, inventory by kind and the most exploitable objects"></picture><figcaption><p>Overview</p></figcaption></figure>

1. **Export** downloads the page as a PDF, or the tenant's data in other formats. See [Export](#export).
2. The row of figures says how much was measured before you read a score. Select a figure to open the records behind it. See the table below.
3. **Posture score** grades classic cryptographic risk out of 100, weighted by each asset's worst open finding. The bar below counts the assets by their worst finding: **critical**, **high**, **medium**, **low** or **clean**.
4. **Quantum readiness** is the share of the inventory with no harvest-now, decrypt-later exposure, out of 100. The bar counts **quantum-exposed** and **quantum-safe** assets.
5. **Open findings by severity (count)**. Select a bar to open the queue at that severity, or **Findings** for every open finding.
6. **Inventory by kind (count)**: certificates, TLS endpoints, keys, protocols, and algorithms and libraries. **Inventory** opens [Crypto Assets](../crypto-assets/README.md).
7. **Exploitable cryptographic objects** lists the worst open findings first, with the rule behind each one and when it was last seen. **Findings** opens the queue.

| Figure | Shows | Opens |
| --- | --- | --- |
| **Cryptographic assets** | Every crypto asset Keystone keeps, and how many are certificates. | [Crypto Assets](../crypto-assets/README.md) |
| **Open findings** | Open findings, and how many concern post-quantum readiness. Red when one is critical. | [Findings](../findings/README.md) |
| **Coverage** | **Complete**, **Partial**, **Stale** or **Not measured**: how much of the scope the latest scans really read. | [Scans](../scans/README.md) |
| **Targets measured** | Scan targets fully measured, out of the enabled ones, with how many are partial, stale or not measured. | [Scans](../scans/README.md) |
| **Latest scan jobs** | Jobs of the latest scans that completed, with how many were partial, failed, skipped or canceled. | [Scans](../scans/README.md) |
| **Last scan** | When the last scan ran, and how many targets are turned off. | [Scans](../scans/README.md) |

A score without coverage is unreadable: 100 can mean a clean estate or one nobody looked at. Read **Coverage** first. When it is not **Complete**, part of the scope was not read, and the scores cover only what was.

The severity weights behind the posture score are set in [Settings](../settings/README.md#scoring).

## Find where the risk is

<figure><picture><source srcset="../.gitbook/assets/keystone-overview-heatmap-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-overview-heatmap.webp" alt="The Risk heatmap with its Networks, Databases and Repositories tabs, the score trend and TLS endpoints by key exchange"></picture><figcaption><p>Risk heatmap and trends</p></figcaption></figure>

Scroll down to **Risk heatmap**.

1. **Networks**, **Databases** and **Repositories** switch the heatmap between hosts, databases and code repositories.
2. The rows are the five hosts, databases or repositories with the most open findings, with one shaded cell per severity. The line above counts the open findings of all of them, and its link opens the findings queue with the rest. The darker the cell, the more findings. Select a cell to open the findings queue for that row and severity.
3. **Posture and quantum readiness scores over time** shows how the two scores moved. A point is recorded each time a scan completes, so the line starts from the second completed scan.
4. **TLS endpoints by key exchange (count)** shows how many endpoints negotiated a hybrid post-quantum key exchange. **Exposed assets** opens the open post-quantum findings in [Findings](../findings/README.md).

## Read the distributions

<figure><picture><source srcset="../.gitbook/assets/keystone-overview-trends-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-overview-trends.webp" alt="The lower Overview panels: IT assets by exploitability, certificates by time to expiry, negotiated protocols, public keys, the top posture rules and cryptographic libraries"></picture><figcaption><p>Distributions</p></figcaption></figure>

1. **IT assets by exploitability (count)**: hosts and services by how exposed their classic cryptography is, weighted by business impact. **IT assets** opens [IT Assets](../it-assets/README.md).
2. **Certificates by time to expiry (count)**: certificates by the time they have left. **Certificates** opens the certificates in [Crypto Assets](../crypto-assets/README.md).
3. **TLS endpoints by negotiated protocol (count)**: the TLS or SSL version each endpoint really agreed to. Old versions show in the high severity colour.
4. **Top 8 posture rules by open findings (count)**: the rules that raise the most open findings, so one fix can close many.

Below them, **Public keys by algorithm (count)** shows the algorithm and size of every public key, and **Cryptographic libraries by asset count** shows which libraries the code and hosts use.

Each chart has **More actions** (the three dots): change the chart type, **Show as table**, **Export PNG**, **Export CSV**, or **Maximize** to open it larger.

## Export

**Export**, at the top right of every Overview page, offers:

| Choice | You get |
| --- | --- |
| **PDF** | This page as a report. |
| **CycloneDX 1.7 CBOM**, **CycloneDX 1.6 CBOM** | The tenant's cryptographic inventory as a bill of materials, with its scope stated. |
| **Code findings (SARIF)** | Code findings for code hosts and editors. |
| **Findings (CSV)** | Every posture finding and its state. |
| **Cryptographic inventory (CSV)** | Every cryptographic asset. |
| **Posture report (JSON)** | Scores, coverage and the most exposed assets. |
| **Migration plan (JSON)** | The order in which to move to quantum-safe cryptography. |

See [Reports](../reports/README.md#export-a-page-or-the-data).

## Who can do what

| To | You need |
| --- | --- |
| Open the Overview | `keystone_targets:read` |
| See findings in the panels | `keystone_findings:read` |
| See the inventory figures | `keystone_assets:read` |
| Export the reports and the CBOM | `keystone_reports:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Nothing has been scanned yet** | No scan target exists, so no posture can be reported. | Select **Add a scan target**. See [Create a scan profile](../scans/create-a-scan-profile.md). |
| A count of targets **never scanned** | Targets exist but no scan has completed. | Select **Run a scan**. See [Run a scan](../scans/run-a-scan.md). |
| **No scanner that may run a scan is online.** | Every scanner is offline. | Check the scanners in [Scanning Fabric](../scanning-fabric/README.md). |
| **The coverage count is inconsistent: do not read these scores as complete.** | The counts behind coverage do not add up. | Run the scans again. If it stays, contact support. |
| **Coverage** reads **Partial** or **Stale** | Some targets were not fully read, or their evidence is old. | Open **Coverage** and look at the jobs that did not complete. |
| **One sample so far** on the trend | Only one scan has completed. | Wait for the next scan. |

## Next steps

- [Findings](../findings/README.md)
- [Certificate posture](../certificate-posture/README.md)
- [Post-quantum migration](../post-quantum-migration/README.md)
