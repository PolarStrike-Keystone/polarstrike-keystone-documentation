---
description: "The error codes and refusal messages Keystone routes return, with their HTTP status, meaning and the action that resolves them."
tags: [Keystone, Error codes, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Error codes

When the Control Plane refuses a Keystone request, the Console shows the code and message it returned. Most Keystone refusals use the platform codes `VALIDATION_001` (400) and `CONFLICT` (409) with a message that names the field or the state; the Keystone-specific codes are listed below.

## Platform codes

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `UNAUTHENTICATED` | 401 | The session expired or is missing. | Sign in again. |
| `FORBIDDEN` | 403 | Your roles lack the permission the route needs. | See [Permissions](permissions.md). |
| `FEATURE_NOT_LICENSED` | 403 | No license covers Keystone. | See [Licensing](/docs/platform). |
| `PRODUCT_HARD_LOCKED` | 423 | The Keystone license is hard-locked. | Renew or correct the license. |
| `LICENSE_READ_ONLY` | 423 | A soft lock makes Keystone read-only. | Correct the license. |
| `NOT_FOUND` | 404 | The record does not exist in your realm. | Refresh the view. |
| `CONFLICT` | 409 | The record changed or its state refuses the change, for example a finding re-graded by fresh evidence. | Refresh, review and retry. |
| `VALIDATION_001` | 400 | A field is missing or invalid; the message names it. | Correct the field. |
| `RATE_LIMITED` | 429 | Too many requests. | Wait and retry. |
| `DATABASE_001`, `SERVER_001` | 500 | An internal failure. | Retry; collect the Control Plane log if it persists. |

## Keystone codes

| Code | Where | Meaning | What to do |
| --- | --- | --- | --- |
| `SCANNER_REQUIRES_NODE_IDENTITY` | Scanning Fabric | A scanner route was called without a Node client certificate. | Only enrolled Nodes over mutual TLS can lease scan jobs. |
| `KEYSTONE_TDE_ROTATION_REFUSED` | Lifecycle | The database refused a TDE master-key rotation. | Fix the database state and request a new rotation. |
| `SECRET_REF_001` | Scans | A secret reference did not resolve, for example the repository evidence fingerprint key or a profile credential. Job diagnostics classify it as `secret-reference`. | Check the reference in Secrets and [Settings](../settings/README.md). |
| `LICENSE_CAPACITY_EXHAUSTED` | Licensing | A resource cannot be created because its licensed capacity is exhausted. | See [Licensing](/docs/platform). |

## Messages you may see

| Message | Meaning | What to do |
| --- | --- | --- |
| **Not a supported CycloneDX CBOM: expected bomFormat CycloneDX, specVersion 1.6 or 1.7, and a components array.** | The import file is not a supported CBOM. | Export CycloneDX 1.6 or 1.7. |
| **The target changed after this request. Open a new approval for its current version.** | A protected profile was edited after the approval request. | Request a new approval. |
| **One or more findings changed. Keystone refreshed the current evidence; review it before deciding again.** | A finding changed during your decision. | Review and decide again. |
| **Revoke governed rule exceptions before changing their finding decisions.** | A rule exception covers the finding. | Revoke it in Posture Rules. |
| "the database still reports the key it had before this rotation, so the rotation did not take effect; a new rotation can be requested" | A TDE rotation did not take effect. | Request a new rotation. |
| Job diagnostic noting a license limit for `crypto_assets` | New assets were left out at the license limit. | See [Licensing](/docs/platform). |

## Related

- [Permissions](permissions.md)
- [Scans](../scans/README.md)
- [Before you begin](../before-you-begin.md)
