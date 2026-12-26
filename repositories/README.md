---
description: "Browse the cryptography in your source code repository by repository, down to the file and line, and follow each finding from the list into the code."
tags: [Keystone, Repositories, Source code]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Repositories

Repositories shows the cryptography in your source code: weak, hardcoded or not post-quantum algorithms, keys written into the code, and every cryptographic call, at the file and line where it is. Keystone reads a repository on the server, on a scanner Node, or in your own pipeline with the same analyzer.

Open **Discover**, then **Repositories**.

| You want to | Read |
| --- | --- |
| Compare repositories | [Read the list](#read-the-list) |
| Explore one repository | [Open a repository](#open-a-repository) |
| List a repository's findings | [Read its findings](#read-its-findings) |
| See a finding in its code | [See a finding in the code](#see-a-finding-in-the-code) |
| Add a repository or scan it in a pipeline | [Register a repository](register-a-repository.md) |

## Read the list

<figure><picture><source srcset="../.gitbook/assets/keystone-repositories-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-repositories.webp" alt="Repositories on the Browse tab with the Scan Profiles and Repository and CI tabs and each repository with its address, worst severity, findings, cryptography in use, commit and last scan"></picture><figcaption><p>Repositories</p></figcaption></figure>

**Browse** lists every repository that was scanned.

1. **Scan Profiles**: the repositories scanned on a schedule or by hand. See [Create a scan profile](../scans/create-a-scan-profile.md).
2. **Repository & CI**: registered repositories, and the **Keystone Scanner** for your computer or a pipeline. See [Register a repository](register-a-repository.md).
3. Select a repository to open it. See [Open a repository](#open-a-repository).
4. **Worst severity**: the most severe of its findings.
5. **Cryptography in use**: every algorithm and call the code uses, findings or not. **Findings** beside it counts only what a Posture Rule graded.

**Commit** is the commit the last scan read, and **Last scan** when it ran.

## Open a repository

<figure><picture><source srcset="../.gitbook/assets/keystone-repository-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-repository.webp" alt="A repository with its findings by severity, commit, last scan and coverage, the file explorer, the Cryptography in use switch and the Code and Findings views"></picture><figcaption><p>A repository</p></figcaption></figure>

At the top: its **Findings**, how many of each severity, the **Commit**, the **Last scan** and its **Coverage**.

1. **Open repository** opens it at its host. **Scan profiles** beside it opens the profiles.
2. **Coverage**: **Whole repository**, or **Partial** when the scan stopped at a limit or left files out.
3. The file explorer. Select a folder or a file; **Go to file** finds one by its path.
4. **Cryptography in use**: also show the uses that are not findings.
5. **Code** and **Findings**: the code of the file, or the findings under the path you chose.

## Read its findings

<figure><picture><source srcset="../.gitbook/assets/keystone-repository-findings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-repository-findings.webp" alt="The findings of a repository with the Severity, Finding, Algorithm and Language filters and each finding with its severity, algorithm, location and status"></picture><figcaption><p>Findings of a repository</p></figcaption></figure>

Select **Findings**.

1. **Severity** narrows the findings. **Finding**, beside it, narrows them to one kind.
2. **Algorithm** narrows them to an algorithm, such as RSA or SHA-1. **Language** narrows them to a language.
3. **Location**: the file and line.
4. Select a finding to open its evidence beside the code. There, **More actions** offers **Show in code**, and the decisions of [Decide a finding](../findings/decide-a-finding.md).

## See a finding in the code

<figure><picture><source srcset="../.gitbook/assets/keystone-repository-code-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-repository-code.webp" alt="A source file of a repository open at the line of a finding, with the finding marked in the code"></picture><figcaption><p>A finding in the code</p></figcaption></figure>

1. The explorer opens on the file. The code shows the finding on its line; select the mark to open the finding again.

Keystone reads more than 90 languages and file types. See [Languages and analyzers](languages-and-analyzers.md).

## Who can do what

| To | You need |
| --- | --- |
| Browse repositories and their findings | `keystone_findings:read` |
| Register repositories and change profiles | `keystone_targets:manage` |
| Scan a repository | `keystone_scans:execute` |
| Decide a finding | `keystone_findings:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **This path is not in the latest scan** | The file moved, or no longer uses cryptography. | Choose a file from the explorer. |
| **No findings here** | Nothing was graded under this path. | Turn on **Cryptography in use** to see every use. |
| **Coverage** reads **Partial** | The scan reached a limit or left files out. | Open the last run in [Scans](../scans/README.md) and read **What it could not read**. |

## Next steps

- [Register a repository](register-a-repository.md)
- [Languages and analyzers](languages-and-analyzers.md)
- [Findings](../findings/README.md)
