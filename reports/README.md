---
description: "Keep Keystone reports: the posture report, the post-quantum migration plan and the CycloneDX CBOM, the run history, schedules, and exporting any page or the tenant's data."
tags: [Keystone, Reports, CBOM]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Reports

Reports turns the graded inventory into documents you can keep and hand on: a posture report for leadership, the post-quantum migration plan, and a CBOM (a cryptographic bill of materials in CycloneDX format) for other tools. Each run is kept so you can open or download it later.

Open **Overview**, then **Reports**.

| You want to | Read |
| --- | --- |
| Find a report that was made earlier | [Read the run history](#read-the-run-history) |
| Read a report in the Console | [Open a report](#open-a-report) |
| Make a report now or on a schedule | [Generate a report](generate-a-report.md) |
| See which reports are made on their own | [Read the schedules](#read-the-schedules) |
| Download a page or the tenant's data | [Export a page or the data](#export-a-page-or-the-data) |

## The three reports

| Report | Contains |
| --- | --- |
| **Posture** | Posture scores, how findings and assets are spread, and the riskiest IT assets. |
| **Migration plan** | The post-quantum migration order and what has to move together. See [Post-quantum migration](../post-quantum-migration/README.md). |
| **CBOM (CycloneDX)** | Every cryptographic object as a CycloneDX bill of materials, version 1.7 or 1.6. |

## Read the run history

<figure><picture><source srcset="../.gitbook/assets/keystone-reports-runs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-reports-runs.webp" alt="Report runs with the Report, Status and Trigger filters, Generate report and the run history"></picture><figcaption><p>Report runs</p></figcaption></figure>

1. **Schedules** lists the reports made on their own. See [Read the schedules](#read-the-schedules).
2. **Report**, **Status** and **Trigger** narrow the history to some reports, to runs in some states, or to runs started by hand or by a schedule.
3. **Generate report** makes a report now. See [Generate a report](generate-a-report.md).
4. Select a run to open its report and download it. See [Open a report](#open-a-report).
5. **Export** downloads this page or the tenant's data. See [Export a page or the data](#export-a-page-or-the-data).

| Column | Shows |
| --- | --- |
| **Report** | The report, with the CycloneDX version for a CBOM. |
| **Trigger** | **Manual** when somebody generated it, **Schedule** when a schedule did. |
| **Status** | See the table below. |
| **Requested** | When the run was asked for. |

| Status | Means |
| --- | --- |
| **Pending** | The report is waiting for an available worker. |
| **Running** | The report is being made. |
| **Retry** | The first attempt failed; an automatic retry is scheduled. |
| **Completed** | The report is ready to open and download. |
| **Failed** | The run failed and has no document. The reason shows when you open it. |

## Open a report

<figure><picture><source srcset="../.gitbook/assets/keystone-report-document-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-report-document.webp" alt="A posture report run open in its sheet, with when it was requested, its trigger, Export and the report's scores and charts"></picture><figcaption><p>A report</p></figcaption></figure>

Select a run in **Report runs**.

1. **Requested** and **Trigger**: when the run was asked for, and whether a person or a schedule asked.
2. **Export** downloads the report as it was recorded, or as a PDF. A posture report or a migration plan is recorded as JSON, a CBOM as CycloneDX JSON.

A posture report shows the scores, the coverage they rest on, how findings and assets are spread, and the IT assets ranked by exploitability, business impact and exposure. A migration plan shows the migration order and the objects that move together. A CBOM shows its CycloneDX version, how many components it holds and the components by kind.

## Read the schedules

<figure><picture><source srcset="../.gitbook/assets/keystone-reports-schedules-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-reports-schedules.webp" alt="Report schedules listing each report with when it runs and its state, and Schedule a report"></picture><figcaption><p>Schedules</p></figcaption></figure>

Select **Schedules**. Each report can have one schedule.

1. **Schedule a report** adds a schedule. See [Schedule a report](generate-a-report.md#schedule-a-report).
2. **Runs** says when the report is made, such as **Every Monday at 06:00 UTC**.
3. **State**: **Enabled**, or **Disabled** for a schedule that is paused but kept.

Select a schedule to change it. To stop a report being made, open its schedule and turn off **Enabled**; the reports it already made stay in **Report runs**.

## Export a page or the data

<figure><picture><source srcset="../.gitbook/assets/keystone-export-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-export-menu.webp" alt="The Export menu with PDF, the CycloneDX 1.7 and 1.6 CBOMs, code findings as SARIF, findings and the cryptographic inventory as CSV, and the posture report and migration plan as JSON"></picture><figcaption><p>Export</p></figcaption></figure>

**Export** sits at the top right of every Overview page. It does not keep a run: it downloads what the tenant holds now.

1. **PDF** makes the page into a report. It waits for every panel; when it is ready, a notice offers to open or download it.
2. **CycloneDX 1.7 CBOM** and **CycloneDX 1.6 CBOM**: the tenant's cryptographic inventory, with its scope stated, for tools that read CycloneDX.
3. **Code findings (SARIF)**: the findings from source code, for code hosts and editors. **Findings (CSV)** and **Cryptographic inventory (CSV)** sit below it.
4. **Posture report (JSON)** and **Migration plan (JSON)**: the same content as the reports, read now.

A repository page has its own **Export**, which offers that repository's findings as SARIF or CSV. See [Repositories](../repositories/README.md).

## Who can do what

| To | You need |
| --- | --- |
| See, open and download reports, and export | `keystone_reports:read` |
| Generate reports and manage schedules | `keystone_reports:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No report runs yet** | Nobody generated a report and no schedule ran. | Select **Generate report**. |
| **This report run failed and has no document.** | The run failed. | Generate the report again. If it fails again, contact support with the time of the run. |
| **The report is waiting for an available worker.** | Every report worker is busy. | Wait: the run starts on its own. |
| **Report download failed** | The report could not be read. | Try again. A run that is not **Completed** has nothing to download. |
| **Posture is not measured yet** | No completed scan has built the inventory. | Run a scan first. See [Run a scan](../scans/run-a-scan.md). |

## Next steps

- [Generate a report](generate-a-report.md)
- [Post-quantum migration](../post-quantum-migration/README.md)
- [Import a CBOM](../imports/import-a-cbom.md)
