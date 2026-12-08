---
description: "Import a CycloneDX 1.6 or 1.7 CBOM into Keystone, check what it brought, and import newer versions into the same source."
tags: [Keystone, Imports, CBOM]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Import a CBOM

Import a CBOM when another tool or a supplier already describes the cryptography of a system you cannot scan. Keystone reads CycloneDX 1.6 and 1.7 CBOM files in JSON that list their components.

Before you start, you need `keystone_imports:manage`.

## Import the file

<figure><picture><source srcset="../.gitbook/assets/keystone-imports-upload-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-imports-upload.webp" alt="Imports with Import CBOM file, a source with the objects it imported and a source whose last import failed"></picture><figcaption><p>Import a CBOM</p></figcaption></figure>

Open **Discover**, then **Imports**.

1. **Import CBOM file**: choose the file. Keystone creates a source named after the file and imports it. A message says how many cryptographic objects were imported and how many findings were opened.
2. **Imported**: the objects the source brought.
3. **Last import**: a failure here means the file was refused. The source stays, with that failure, so you can see the file was offered.

{% hint style="success" %}
The new source shows its **Imported** count and its **Last import**. The objects appear in [Crypto Assets](../crypto-assets/README.md).
{% endhint %}

## Import a newer version

<figure><picture><source srcset="../.gitbook/assets/keystone-imports-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-imports-menu.webp" alt="The actions of an imported source: import a newer file into it, or delete it"></picture><figcaption><p>Source actions</p></figcaption></figure>

Select the source.

1. **Import a newer file**: choose the new version. It joins the source's history, and the source's **Imported** and **Last import** follow it.
2. **Delete** is only for a source that was never imported from.

## Who can do what

| To | You need |
| --- | --- |
| Import files | `keystone_imports:manage` |
| See sources | `keystone_imports:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Not a supported CycloneDX CBOM: expected bomFormat CycloneDX, specVersion 1.6 or 1.7, and a components array.** | The file is not a CycloneDX 1.6 or 1.7 CBOM. | Export it again as CycloneDX 1.6 or 1.7. |
| **Could not read the file: it is not valid JSON.** | The file is not JSON. | Check you chose the JSON export. |
| A warning says objects were left out | Your License allows no more crypto assets. | Ask your administrator to raise the License, then import again. |

## Next steps

- [Imports](README.md)
- [Decide a finding](../findings/decide-a-finding.md)
- [Generate a report](../reports/generate-a-report.md)
