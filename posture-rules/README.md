---
description: "Read the Posture Rules that grade cryptography into findings, add custom rules in versioned packs, approve scoped exceptions, and follow the regrading of the estate after a change."
tags: [Keystone, Posture Rules]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Posture Rules

A Posture Rule turns observed cryptography into a finding: it says which values are weak, how severe that is and how to fix it. Keystone ships its own signed rules, and you can add custom rules for your own baseline. Every change to the rules regrades the whole estate.

Open **Assess & Comply**, then **Posture Rules**.

| You want to | Read |
| --- | --- |
| Find a rule | [Read the rules](#read-the-rules) |
| See exactly when a rule is raised | [Open a rule](#open-a-rule) |
| Grade with your own rules | [Add custom rules](#add-custom-rules) |
| Accept a rule's findings for one scope | [Add a scoped exception](#add-a-scoped-exception) |
| Follow the regrading after a change | [Follow re-evaluations](#follow-re-evaluations) |

## Read the rules

<figure><picture><source srcset="../.gitbook/assets/keystone-rules-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-rules.webp" alt="Posture Rules with the Rules, Custom rules, Exceptions and Re-evaluations views, the Category and State filters, Rule release and each rule with its key, category, severity and whether it grades"></picture><figcaption><p>Posture Rules</p></figcaption></figure>

1. **Re-evaluations**, **Exceptions** and **Custom rules** are the other views of the page. See [Follow re-evaluations](#follow-re-evaluations), [Add a scoped exception](#add-a-scoped-exception) and [Add custom rules](#add-custom-rules).
2. **Category** narrows the rules to **Certificate**, **Protocol**, **Cipher**, **Pqc** (post-quantum), **Database**, **Filesystem** or **Kms**. **Severity**, beside it, narrows them by severity.
3. **State**: **Grading** or **Not grading**.
4. **Rule release** shows the signed release of Keystone's own rules that this tenant grades with, and the custom rules it replaced. See [The rule release](#the-rule-release).
5. Select a rule to open it. See [Open a rule](#open-a-rule).

| Column | Shows |
| --- | --- |
| **Rule** | What the rule finds, such as **TLS 1.0 accepted**. |
| **Key** | The rule's short name, used in reports and exports. |
| **Category** | The part of cryptography it looks at. |
| **Severity** | **Critical**, **High**, **Medium** or **Low**. |
| **Post-quantum** | **Yes** for a rule about readiness for a quantum computer. |
| **Enabled** | **Always on** for Keystone's own rules, **On** or **Off** for custom rules. |

## Open a rule

<figure><picture><source srcset="../.gitbook/assets/keystone-rule-detail-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-rule-detail.webp" alt="A posture rule page with its sections, the rule's status, category, what it selects and its severity, the conditions it is raised on and the exact expression"></picture><figcaption><p>A posture rule</p></figcaption></figure>

1. The sections of the rule: **Definition**, **Findings by status**, **Governance contract**, **Applies to**, **Remediation** and **Compliance**.
2. **Severity set by**: for Keystone's own rules, the compliance frameworks and NIST guidance; it cannot be changed. For a custom rule, this tenant.
3. The conditions the rule is raised on, in words: what is observed, how it is compared, and the value.
4. **Exact expression**: the condition as the grading engine evaluates it.

<figure><picture><source srcset="../.gitbook/assets/keystone-rule-detail-findings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-rule-detail-findings.webp" alt="The findings of a posture rule by status, and its governance contract with the evidence it needs and its sources"></picture><figcaption><p>Findings and governance</p></figcaption></figure>

Scroll down.

1. **Findings by status**: the rule's current findings in each status. Select a status to open those findings in the queue.
2. **Governance contract**: the evidence that must exist before the rule can decide, and the publications behind it. A rule without the evidence it needs leaves the object **Not determined** rather than guessing.

**Applies to** names the objects the rule grades, **Remediation** says how to fix what it finds, and **Compliance** lists the framework requirements it stands for. See [Compliance posture](../compliance-posture/README.md).

## Add custom rules

<figure><picture><source srcset="../.gitbook/assets/keystone-rule-new-version-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-rule-new-version.webp" alt="The New rule pack version sheet with the pack's name, version and key, and the first rule with its name, key, severity, what it looks at and where it is found"></picture><figcaption><p>A new rule pack version</p></figcaption></figure>

Custom rules come in versioned packs. Select **Custom rules**, then **Add version**.

1. **Pack**: the pack's **Name**, **Version** and **Key**. Grading does not change until a version is tried and activated.
2. **Rule 1**: the rule's **Name**, **Key** and **Severity**. **Add rule** below adds another.
3. **Looks at**: the kind of object the rule grades, such as a certificate or a TLS endpoint. Then build its conditions: a field, a comparison and a value, combined with all or any.
4. **Found in**: where the objects come from, such as networks or repositories. Further down, **What it finds**, **What to do about it**, **Requirements it stands for**, **A quantum computer breaks it** and **Enabled**.
5. **Validate and stage** checks the pack and keeps it as a staged version. It does not grade anything yet.

Then try the version: select it, then **Trials** runs it against the evidence the scans already kept and shows how the findings would change. A version can be activated only from its newest complete trial, less than 24 hours old. When Keystone's own release later covers a custom rule, the release replaces it.

## Add a scoped exception

<figure><picture><source srcset="../.gitbook/assets/keystone-rule-exception-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-rule-exception.webp" alt="The Add exception dialog with the rule key, domain, expiry, subject, audit reason and Add exception"></picture><figcaption><p>A scoped exception</p></figcaption></figure>

An exception accepts a rule's findings for one scope until it expires. The evidence stays visible; only the decision on the matching findings changes. Select **Exceptions**, then **Add exception**.

1. **Rule key**: the rule the exception is for, as shown in the **Key** column.
2. **Domain**: where it applies, such as networks or repositories, or **All domains**.
3. **Expires**: when the exception ends and the findings return.
4. **Subject or trailing-* prefix**: one exact subject, or a prefix ending in `*`, such as `repository/path/*`. A bare `*` is never accepted.
5. **Audit reason**: why the exception is acceptable.
6. **Add exception** records it with your name and grades all assets again.

### Require a second person

By default the person who adds an exception also approves it. A tenant that wants a second person turns on **Require an independent reviewer for exceptions to Keystone rules**. See [Scoped settings](/docs/platform/administration/scoped-settings.md).

An exception then waits in **Approvals** until somebody else with `keystone_rules:manage` approves it, and no finding changes before that. A request that nobody decides ends after 7 days. **Exceptions** shows how many requests wait. See [Approve or reject a request](/docs/platform/approvals/decide-a-request.md).

To end an exception early, select its row, then **Revoke the exception**, and give a reason. Its findings reopen when no other exception covers them.

## Follow re-evaluations

Select **Re-evaluations**. Each row is one regrading of every asset after the rules changed: a rule release, a custom rule version or an exception. **Status** and **Progress** say how far it has got, and the counts say how many assets were regraded, how many findings opened and resolved, and how many assets lacked the evidence a rule needs. **Status** and **Change** above the table narrow the list.

## The rule release

Keystone's own rules come signed with Keystone. **Rule release** opens the release this tenant grades with: its **State**, its **Kind**, when it was **Issued** and when it was **Applied to this tenant**, and any custom rule the release replaced. When a new release is still being applied, the page says so and grading waits until it finishes.

## Who can do what

| To | You need |
| --- | --- |
| See the rules, the release and the re-evaluations | `keystone_rules:read` |
| Add custom rule versions, try and activate them, add and revoke exceptions | `keystone_rules:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The tenant is still taking this rule release. Grading is stopped until it finishes.** | A new release of Keystone's rules is being applied. | Wait. Grading resumes on its own. |
| **This Control Plane does not carry the rule release the cluster accepted, so scans are stopped.** | This Control Plane runs an older release than the rest of the cluster. | Ask your administrator to update the Control Plane. |
| **Validate and stage** is not available, with a reason | A field of the pack is missing or not valid. | Correct what the reason names. |
| **Add exception** is not available | A field is missing, or the subject is a bare `*`. | Fill in every field, with an exact subject or a prefix. |
| A re-evaluation shows **Failed** | The regrading stopped. | Select its row, then **Retry**, and give a reason. |

## Next steps

- [Findings](../findings/README.md)
- [Compliance posture](../compliance-posture/README.md)
- [Settings](../settings/README.md)
