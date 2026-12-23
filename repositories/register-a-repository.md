---
description: "Register a repository so Keystone can scan it and a pipeline can send its results under the same project key, choose how it is read and set the gate that fails a pipeline."
tags: [Keystone, Repositories, CI]
publishedAt: "2026-11-20"
updatedAt: "2026-12-23"
---

# Register a repository

A registered repository has a project key, a way for Keystone to read it, and a pipeline gate. Keystone scans it on the server or a scanner Node, and a pipeline that runs the local and CI scanner sends its results to the same place.

Before you start, you need `keystone_targets:manage`. For a private repository, connect its host as an integration, or store a credential as a secret.

| You want to | Read |
| --- | --- |
| Say which repository it is | [Name the repository](#name-the-repository) |
| Give it a key and access | [Set its key and access](#set-its-key-and-access) |
| Decide when a pipeline fails | [Set the pipeline gate](#set-the-pipeline-gate) |
| Scan in your own pipeline | [Scan in a pipeline](#scan-in-a-pipeline) |

## Name the repository

<figure><picture><source srcset="../.gitbook/assets/keystone-repo-register-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-repo-register.webp" alt="The Register repository sheet with the repository's address, who hosts it, its owner and name and its main branch"></picture><figcaption><p>Register a repository</p></figcaption></figure>

Open **Discover**, then **Repositories**. Select **Repository & CI**, then **Register repository**.

1. **Address**: the clone address. Keystone fills in most of the rest from it.
2. **Hosted by**: the Git host, or **Generic Git** for any other.
3. **Owner** and **Name**: the repository's owner and name at the host.
4. **Main branch**: the branch scanned by default.

## Set its key and access

<figure><picture><source srcset="../.gitbook/assets/keystone-repo-register-access-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-repo-register-access.webp" alt="What a repository is called in Keystone, the project key a pipeline sends its results under, and how Keystone reads the repository"></picture><figcaption><p>In Keystone and access</p></figcaption></figure>

1. **In Keystone**: the **Name** it is shown under.
2. **Project key**: the key a pipeline sends its results under. Keep it stable.
3. **Access**: how Keystone reads the repository when it scans. A pipeline scans its own checkout.
4. **Reads with**: **Nothing, it is public**, **A connected integration**, or **A credential** kept as a secret.

Further down, **What is scanned** sets the paths and kinds of files every scan of it reads, and **Limits** the files, size and time a scan may use. Files in the repository cannot change them.

## Set the pipeline gate

<figure><picture><source srcset="../.gitbook/assets/keystone-repo-register-gate-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-repo-register-gate.webp" alt="The pipeline gate of a repository: what makes a pipeline fail, whether an incomplete scan passes, and Register repository"></picture><figcaption><p>Pipeline gate</p></figcaption></figure>

1. **Pipeline gate**: when a pipeline that sends its results here fails.
2. **Fails on**: **Any finding**, or **Chosen severities and rules**, then the **Severities** and **Rules**.
3. **Pass when a scan did not read everything**: leave it off so an incomplete scan fails the pipeline.
4. **Register repository** saves it.

To scan it from the Console, select its row in **Repository & CI**, choose the **Git ref** and the **Execution host**, and select **Start scan**.

## Scan in a pipeline

<figure><picture><source srcset="../.gitbook/assets/keystone-repo-scanner-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-repo-scanner.webp" alt="The Local and CI scanner sheet with the operating system and package to download, how to set it up, how to scan a checkout and Manage API keys"></picture><figcaption><p>Local and CI scanner</p></figcaption></figure>

Select **Local and CI scanner** on **Repository & CI**. The scanner reads a checkout where it is, with the analyzer Nodes use, and answers with the repository's gate.

1. **Operating system**: **Windows** or **Linux**.
2. **Package**: the kind of package to install. Once an administrator publishes the scanner under **System**, **Software**, check the download against the **SHA-256** shown. Until then the sheet says no package is published and shows what each package needs. The scanner is also in PolarStrike Cloud, under **Downloads**. See [Download the software](/docs/platform/download-software.md).
3. **Set it up**: how to install it.
4. **Scan a checkout**: the command to run in the pipeline.
5. **Manage API keys**: create the API key the pipeline signs in with, with the Keystone CI permissions. Keep it in a file the pipeline reads, never in the project.

Runs from a pipeline show the trigger **CI / client** in [Scans](../scans/README.md).

## Who can do what

| To | You need |
| --- | --- |
| Register and change repositories | `keystone_targets:manage` |
| Scan one from the Console | `keystone_scans:execute` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Register repository** is not available, with a reason | A required field is missing. | Complete what the reason names. |
| Its scan action is not available, with a reason | The repository is not active, or Keystone cannot read it. | Check **State** and **Reads with**. |
| The pipeline fails though there are no findings | The scan did not read everything, and the gate does not let that pass. | Open the run in [Scans](../scans/README.md) and read **What it could not read**. |

## Next steps

- [Repositories](README.md)
- [Languages and analyzers](languages-and-analyzers.md)
- [Run a scan](../scans/run-a-scan.md)
