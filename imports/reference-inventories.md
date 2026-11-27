---
description: "Read public repository identities, site names and offline protocol examples installed for your Keystone realm."
tags: [Keystone, Imports, Reference inventories]
publishedAt: "2026-11-21"
updatedAt: "2026-11-21"
---

# Read reference inventories

Open **Discover** > **Imports** and scroll to **Reference inventories**. Expand a catalog to see the entries installed in the selected realm. You need **Keystone Imports Read** (`keystone_imports:read`). The section appears once the realm has at least one reference catalog. See [Keystone permissions](../reference/permissions.md).

| Catalog | What you can read |
| --- | --- |
| **Public GitHub repositories** | Repository owner and name, GitHub repository ID, default branch, verification date, repository URL and public metadata URL. |
| **Public sites** | A label, hostname and category for each listed site. |
| **Offline network protocols** | A searchable collection of synthetic examples showing the fields a protocol method can record. |

## Trace a repository identity

1. Expand **Public GitHub repositories** and find **Rustls**.
2. Read its owner and name, `rustls/rustls`, alongside GitHub repository ID `57920736`. The catalog records the default branch as `main` on its verification date.
3. Use **Metadata source** to find the public GitHub record behind the entry. GitHub’s repository ID lets you distinguish the project from another repository with a similar name.

A catalog entry records where a project was identified. An assessment of software deployed in your environment requires separate evidence, such as a CBOM with component versions and import history. See [Import a CBOM](import-a-cbom.md).

## Interpret an offline example

Expand **Offline network protocols** and search by protocol family, method or fixture ID. The sample fields illustrate the shape of an observation. Use a real observation with its source and collection time when making a finding about an asset. See [Crypto Assets](../crypto-assets/README.md).
