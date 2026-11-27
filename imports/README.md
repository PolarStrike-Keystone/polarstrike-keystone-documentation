---
description: "Understand Imports: bringing external cryptographic inventory into Keystone as CycloneDX CBOM files, with retained provenance per source."
tags: [Keystone, Imports, CBOM]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Imports

Imports bring external cryptographic inventory into current posture. You upload a CycloneDX CBOM; Keystone creates a source record, imports the cryptographic objects, grades them with the Posture Rules and keeps every later import of the same source in its history.

In the Keystone navigation, select **Discover** > **Imports** (`/console/keystone/imports`).

<figure><picture><source srcset="../.gitbook/assets/keystone-imports-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-imports.png" alt="Imported sources with name, kind, imported object count, last import and actions"></picture><figcaption><p>Imported CBOM sources.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| **Imported sources** | **Name**, **Kind**, **Imported**, **Last import**, **Actions** |
| **Import a cryptographic inventory** | **Format**, the CBOM file, and **History** |
| Row actions | **Import a newer CBOM into this source**, **Delete** |
| **Reference inventories** | Public repository metadata, site names and offline protocol examples installed in this realm |

The supported format is a CycloneDX CBOM with `bomFormat` `CycloneDX`, `specVersion` `1.6` or `1.7`, and a `components` array.

## States and badges

| Badge | Meaning |
| --- | --- |
| **Provenance retained** | The source has import history and is kept as immutable provenance; it cannot be deleted. |
| Deletable source | A source without import history can be removed. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View sources and history | `keystone_imports:read` (**Keystone Imports Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Upload and delete | `keystone_imports:manage` (**Keystone Imports Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |

## Tasks

- [Import a CBOM](import-a-cbom.md)
- [Read reference inventories](reference-inventories.md)

## Related

- [Crypto Assets](../crypto-assets/README.md)
- [Reports](../reports/README.md)
- [Findings](../findings/README.md)
