---
description: "Create a scan profile for a Keystone discovery surface: scope entries, credentials, probe options, budgets, schedule and protected approval."
tags: [Keystone, Scans, Scan profiles]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create a scan profile

A scan profile registers infrastructure to scan and how to scan it. Registering the profile records your authorization attestation against your identity and the time.

## Before you begin

- `keystone_targets:manage`: [Permissions](../reference/permissions.md).
- Authorization to scan every entry: [Before you begin](../before-you-begin.md).
- For authenticated surfaces, the credential stored as a Core Secret: [Secrets](/docs/platform).
- A scanner that can reach the entries: [Scanning Fabric](../scanning-fabric/README.md).

## Create the profile

1. Open the Discover view for the surface, for example **Discover** > **Networks**, and select its **Scan Profiles** tab.
2. Select the add button for the surface: **New network profile**, **New database profile**, **New repository profile**, **New host/filesystem profile**, **New cloud KMS profile**, **New secrets-manager profile** or **New Kubernetes profile**.
3. Under **Profile**, enter the name, for example the network segment it covers.
4. Under **Scope**, select **Add entry** for each entry and set its type and value:

{% tabs %}
{% tab title="Network" %}
Entry types `host`, `domain`, `cidr` or `ip`, for example `cidr` `198.51.100.0/24` with **Ports** `443, 8443`. Choose **TLS transport** when a port needs STARTTLS; an explicit transport requires exactly one port.
{% endtab %}
{% tab title="Database" %}
A **Database endpoint** with its engine, for example PostgreSQL, or a **Managed provider inventory**. Choose the **Credential** for authenticated discovery.
{% endtab %}
{% tab title="Repository" %}
A **Source repository** (an HTTPS Git URL or an allowlisted local checkout), an optional **Git ref (branch/tag)** and **Repository credential**, and the **Repository traversal policy**.
{% endtab %}
{% tab title="Cloud KMS and secrets" %}
A **Cloud KMS** entry (label plus credential reference) or a **Secrets manager** entry with its **Provider API origin** and credential, for example HashiCorp Vault.
{% endtab %}
{% endtabs %}

5. Under **How it scans**, set the surface options, for example **Discover common subdomains** for network profiles.
6. Optionally open **Advanced scan options** or **Advanced probe options** to change budgets and timeouts. Blank values inherit the engine defaults.
7. Optionally turn on **Scheduled rescan** with a **Cron** expression such as `0 3 * * *` and a **Timezone** such as `UTC`.
8. Optionally turn on **Require independent approval for each manual scan** to protect the profile.
9. Select the add button again to save the profile.

You can also select **Import scan profile**, paste a profile document and select **Import as disabled**. **Export JSON** and **Clone as disabled** are available on each profile.

{% hint style="success" %}
The profile appears in the list with status **Enabled**. Open it to see its **Definition** and select **Run** (or **Discover** for Kubernetes).
{% endhint %}

## Troubleshooting

| Message or code | Meaning | What to do |
| --- | --- | --- |
| **At least one entry is required.** | **Scope** is empty. | Add an entry. |
| **Complete the required fields.** | A required field is missing. | Fill in the highlighted fields. |
| **Advanced scan options are invalid** | A budget is out of range, for example per-file bytes above the total. | Correct the budget. |
| **Profile document is not valid JSON** | The imported document cannot be parsed. | Fix the JSON and import again. |
| `VALIDATION_001` | The server refused a field; the message names it. | Correct the field. |

## Next steps

- [Run a scan](run-a-scan.md)
- [Approve a protected scan](approve-a-protected-scan.md)
- [Scans](README.md)
