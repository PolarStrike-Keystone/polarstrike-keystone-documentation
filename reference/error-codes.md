---
description: "Look up the codes that Copy error details lists when Keystone refuses a request: what each means and what resolves it."
tags: [Keystone, Error codes, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Error codes

When Keystone refuses a request, the Console explains what happened and what to do. **Copy error details** on the error copies the full report for a ticket, including the codes after **Codes:**. Look a code up here.

## Platform codes

Most refusals use these platform codes, with a message that names the field or the state.

| Code | Means | What to do |
| --- | --- | --- |
| `UNAUTHENTICATED` | The session expired or is missing. | Sign in again. |
| `FORBIDDEN` | Your roles lack the permission the request needs. | See [Permissions](permissions.md). |
| `FEATURE_NOT_LICENSED` | No License covers Keystone. | Ask your administrator to add Keystone to the License. |
| `PRODUCT_HARD_LOCKED` | The Keystone License is locked. | Ask your administrator to renew or correct the License. |
| `LICENSE_READ_ONLY` | The License makes Keystone read-only for now. | Ask your administrator to correct the License. |
| `NOT_FOUND` | The record does not exist in your tenant. | Refresh the view. |
| `CONFLICT` | The record changed, or its state refuses the change, such as a finding graded again by fresh evidence. | Refresh, review and retry. |
| `VALIDATION_001` | A field is missing or invalid; the message names it. | Correct the field. |
| `RATE_LIMITED` | Too many requests in a short time. | Wait and retry. |
| `DATABASE_001`, `INTERNAL_ERROR` | An internal failure. | Retry. If it persists, send the copied details to your administrator. |

## Keystone codes

| Code | Where | Means | What to do |
| --- | --- | --- | --- |
| `SCANNER_REQUIRES_NODE_IDENTITY` | Scanning Fabric | Something other than an enrolled Node tried to take scan jobs. | Only enrolled scanner Nodes take scan jobs. See [Configure scanner Nodes](../scanning-fabric/configure-scanner-nodes.md). |
| `KEYSTONE_TDE_ROTATION_REFUSED` | Lifecycle | The database refused a TDE master-key rotation. | Fix the database's state and request a new rotation. |
| `SECRET_REF_001` | Scans | A secret the scan needs could not be read, such as the evidence key or a profile's credential. | Check the secret, and the evidence key in [Settings](../settings/README.md). |
| `LICENSE_CAPACITY_EXHAUSTED` | Anywhere you add records | The License allows no more of this kind of record. | Ask your administrator to raise the License. |

## Messages you may see

| Message | Means | What to do |
| --- | --- | --- |
| **Not a supported CycloneDX CBOM: expected bomFormat CycloneDX, specVersion 1.6 or 1.7, and a components array.** | The file is not a CycloneDX 1.6 or 1.7 CBOM. | Export it again as CycloneDX 1.6 or 1.7. |
| **The target changed after this request. Open a new approval for its current version.** | A protected profile was edited after its approval was requested. | Request a new approval. |
| **One or more findings changed. Keystone refreshed the current evidence; review it before deciding again.** | A finding changed while you decided. | Review it and decide again. |
| **Revoke governed rule exceptions before changing their finding decisions.** | A rule exception covers the finding. | Revoke the exception in [Posture Rules](../posture-rules/README.md). |

## Next steps

- [Permissions](permissions.md)
- [Scans](../scans/README.md)
- [Before you begin](../before-you-begin.md)
