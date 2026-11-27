---
description: "Upload a CycloneDX 1.6 or 1.7 CBOM to Keystone, review the imported objects and findings, and add newer versions to the same source."
tags: [Keystone, Imports, CBOM]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Import a CBOM

Import a CBOM when another tool or a supplier already describes the cryptography of a system you cannot scan directly.

## Before you begin

- `keystone_imports:manage`: [Permissions](../reference/permissions.md).
- A CycloneDX CBOM file in JSON with `specVersion` `1.6` or `1.7`: [Imports](README.md).

## Upload the file

1. In the Keystone navigation, select **Discover** > **Imports**.
2. Under **Import a cryptographic inventory**, choose the CycloneDX CBOM file.
3. Confirm the upload. The Console reports how many cryptographic objects were imported and how many findings were opened.

{% code title="Minimum shape of an accepted CBOM" %}
```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "components": []
}
```
{% endcode %}

## Import a newer version

Select **Import a newer CBOM into this source** on the source row and choose the new file. The new import joins the same history.

{% hint style="success" %}
The source shows the updated **Imported** count and **Last import** time. The objects appear in [Crypto Assets](../crypto-assets/README.md).
{% endhint %}

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **Not a supported CycloneDX CBOM: expected bomFormat CycloneDX, specVersion 1.6 or 1.7, and a components array.** | The file is not a supported CBOM. | Export the CBOM as CycloneDX 1.6 or 1.7. |
| **Could not read the file: it is not valid JSON.** | The file is not JSON. | Check the file. |
| **Import failed** | The import was refused; the Console shows `code: message`. | Read the code and message. |
| Import result records assets left out | The `crypto_assets` license limit was reached. | See [Licensing](/docs/platform). |

## Next steps

- [Decide a finding](../findings/decide-a-finding.md)
- [Generate a report](../reports/generate-a-report.md)
- [Imports](README.md)
