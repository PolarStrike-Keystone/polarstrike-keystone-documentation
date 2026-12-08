---
description: "Bring the cryptographic inventory that other tools or suppliers describe into Keystone as CycloneDX CBOM files, each kept as a source with its history."
tags: [Keystone, Imports, CBOM]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Imports

Imports bring cryptographic inventory that Keystone cannot scan itself into your posture. You import a CycloneDX CBOM; Keystone creates a source for it, adds its cryptographic objects to the inventory, grades them with the Posture Rules and keeps every later import of the same source.

Open **Discover**, then **Imports**.

## Read the sources

<figure><picture><source srcset="../.gitbook/assets/keystone-imports-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-imports.webp" alt="Imported sources with the search box, Import CBOM file and each source with its kind, the objects it imported and its last import"></picture><figcaption><p>Imports</p></figcaption></figure>

1. **Search imported sources** finds a source by its name. **Kind** and **Last import** narrow the list.
2. **Import CBOM file** imports a file as a new source. See [Import a CBOM](import-a-cbom.md).
3. A source, named after the file it was first imported from. Select it for its actions.
4. **Imported**: how many cryptographic objects it brought.
5. **Last import**: whether the last import succeeded or failed, and when.

## Act on a source

<figure><picture><source srcset="../.gitbook/assets/keystone-imports-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-imports-menu.webp" alt="The actions of an imported source: import a newer file into it, or delete it"></picture><figcaption><p>Source actions</p></figcaption></figure>

1. **Import a newer file**: import the next version of the same CBOM into this source. It joins the source's history.
2. **Delete**: remove a source that was never imported from. A source that was imported from stays, so what it brought keeps its origin.

The imported objects appear in [Crypto Assets](../crypto-assets/README.md), and what they raise in [Findings](../findings/README.md).

## Who can do what

| To | You need |
| --- | --- |
| See sources | `keystone_imports:read` |
| Import files and delete sources | `keystone_imports:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Delete** is not available, with a reason | The source was imported from, and keeps what it brought. | Leave it. Import a newer file into it instead. |
| **Last import** shows a failure | The last file was refused. | Import a corrected file. See [Import a CBOM](import-a-cbom.md). |
| **Import CBOM file** is not available, with a reason | You can see sources but not import. | Ask for `keystone_imports:manage`. |

## Next steps

- [Import a CBOM](import-a-cbom.md)
- [Crypto Assets](../crypto-assets/README.md)
- [Reports](../reports/README.md)
