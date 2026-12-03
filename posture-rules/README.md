---
description: "Understand Posture Rules: the protected rulepack that grades cryptographic evidence, rule keys, categories, severity hardening, custom rule packs, exceptions and decision actions."
tags: [Keystone, Posture Rules]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Posture Rules

Posture Rules connect observed cryptography to severity, findings and posture scoring. Keystone ships a protected rulepack of more than 430 rules across the categories `certificate`, `certificate_issuance`, `cipher`, `code`, `coverage`, `dane`, `database`, `dnssec`, `filesystem`, `hash`, `import`, `key`, `key_exchange`, `kubernetes`, `pqc`, `protocol`, `secret` and `signature`. You can harden a rule's severity, disable it, add a realm rule pack, approve scoped exceptions and define decision actions.

In the Keystone navigation, select **Assess & Comply** > **Posture Rules** (`/console/keystone/rules`).

<figure><picture><source srcset="../.gitbook/assets/keystone-posture-rules-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-posture-rules.png" alt="Posture rules list with rule name, key, category, severity, quantum flag, enabled state and default"></picture><figcaption><p>The protected posture rulepack.</p></figcaption></figure>

## Example rules

| Key | Name | Severity | Post-quantum |
| --- | --- | --- | --- |
| `cert.expired` | Certificate expired | `critical` | No |
| `cert.expiring_30d` | Certificate expiring within 30 days | `medium` | No |
| `cert.rsa_under_2048` | RSA key smaller than 2048 bits | `high` | No |
| `cert.ec_under_256` | EC key smaller than 256 bits | `high` | No |
| `transport.application_tls13_required` | Service negotiated TLS below its protocol minimum | `high` | No |
| `rdp.server_traffic_unencrypted` | RDP server-to-client traffic lacks encryption | `high` | No |
| `pqc.classical_kx` | Classical-only key exchange | `medium` | Yes |
| `pqc.no_hybrid_group` | No hybrid post-quantum key exchange | `medium` | Yes |
| `pqc.classical_signature` | Classical signature algorithm | `low` | Yes |

## What the view shows

| Element | Content |
| --- | --- |
| Columns | **Rule**, **Key**, **Category**, **Severity**, **Quantum**, **Enabled**, **Default** |
| Filters | **Category**, **State**, **Grading** (**Grading**, **Not grading**) |
| Rule detail (`/console/keystone/rules/<key>`) | **Definition** (**Key**, **Category**, **Selects**, **Severity**, **Protection**, **Predicate version**, **Severity floor**), **Applies to**, **Governance** (evidence contract and primary sources), **Remediation**, **Compliance** |
| **Custom rules** | Rules of your own, kept in rule packs: a pack is a named, versioned set you add with **Add version**, try against the evidence kept (**Trials**), **Activate** and **Roll back** as one |
| **Exceptions** | Scoped, dated exceptions to a rule, with **Revoke** |
| **Re-evaluations** | Each re-grading of the estate, and how far it is |
| **Decision actions** | Realm action policy applied after evaluation, for example moving newly opened critical findings into the remediation queue |

Changing a rule queues a full-estate re-evaluation, so existing findings are re-graded.

## States and badges

| Badge | Meaning |
| --- | --- |
| **Pack managed** | A protected built-in rule from the shipped rulepack |
| **Protected on** | The rule's predicate is protected; only severity and enabled state can change |
| **Feeds the quantum-readiness score** | The rule is on the post-quantum axis |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View rules | `keystone_rules:read` (**Keystone Rules Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Rule packs, exceptions, action policy | `keystone_rules:manage` (**Keystone Rules Manage**) | `super_admin`, `realm_owner`, `security_admin` |

A built-in rule's severity is the one its compliance frameworks and NIST guidance set; no realm changes it, and a built-in rule is always on. A finding that does not apply gets a scoped, expiring rule exception instead.

## Related

- [Findings](../findings/README.md)
- [Compliance posture](../compliance-posture/README.md)
- [Settings](../settings/README.md)
