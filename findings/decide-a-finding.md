---
description: "Accept the risk of a finding, suppress it until a date, or return it to the open queue, one finding at a time or several at once, always with a recorded reason."
tags: [Keystone, Findings]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Decide a finding

A decision takes a finding out of the open queue without pretending it is fixed. Every decision records who took it and why, in the finding's history and the audit log. Read why the finding was raised before you decide. See [Open a finding](README.md#open-a-finding).

Before you start, you need `keystone_findings:manage`.

| Decision | Use it when | What happens |
| --- | --- | --- |
| **Accept risk** | You decide not to fix the weakness, for example because a compensating control covers it. | The finding leaves the open queue and stops counting against the posture score. The weakness stays in the inventory. |
| **Suppress** | A fix is planned for a known date. | The finding leaves the queue until the date you choose, then comes back on its own. |
| **Request verification** | The fix is done. | The next scan that sees the object decides: see [Verify a change](verify-a-change.md). |
| **Reopen** | An earlier decision no longer holds. | The finding is open again and counts against the posture score. |

| You want to | Read |
| --- | --- |
| See the decisions a finding offers | [Choose a decision](#choose-a-decision) |
| Keep a weakness you will not fix | [Accept a risk](#accept-a-risk) |
| Hide a finding until a planned fix | [Suppress until a date](#suppress-until-a-date) |
| Decide many findings in one step | [Decide several findings at once](#decide-several-findings-at-once) |

## Choose a decision

<figure><picture><source srcset="../.gitbook/assets/keystone-finding-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-finding-actions.webp" alt="The More actions menu of a finding with Copy finding ID, Accept risk, Suppress, Request verification and Open crypto asset"></picture><figcaption><p>More actions</p></figcaption></figure>

Open the finding, then select **More actions** at the bottom of its sheet.

1. **Accept risk** opens **Accept this risk**. See [Accept a risk](#accept-a-risk).
2. **Suppress** opens **Suppress until**. See [Suppress until a date](#suppress-until-a-date).
3. **Request verification** records that the fix is done. See [Verify a change](verify-a-change.md).
4. **Open crypto asset** opens the object the rule looked at, with every service that uses it.

On a finding that is not open, the menu offers **Reopen** instead. **Copy finding ID** copies the finding's reference for a ticket or an email.

## Accept a risk

<figure><picture><source srcset="../.gitbook/assets/keystone-finding-accept-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-finding-accept.webp" alt="The Accept this risk dialog with the finding, the Reason field and the Accept risk button"></picture><figcaption><p>Accept a risk</p></figcaption></figure>

1. **Reason**: why the risk is acceptable, with the reference of the decision, for example a compensating control and its change number.
2. **Accept risk** records the decision. The Console shows **Finding accepted**.

## Suppress until a date

<figure><picture><source srcset="../.gitbook/assets/keystone-finding-suppress-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-finding-suppress.webp" alt="The Suppress until dialog for two findings with Return to the queue after, the Reason field and the Suppress button"></picture><figcaption><p>Suppress findings</p></figcaption></figure>

1. **Return to the queue after**: **7 days**, **30 days**, **90 days (one quarter)** or **180 days**. There is no indefinite suppression.
2. **Reason**: the planned fix and its reference.
3. **Suppress** takes the findings out of the queue until that date.

## Decide several findings at once

<figure><picture><source srcset="../.gitbook/assets/keystone-findings-bulk-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-findings-bulk.webp" alt="Two findings selected in the queue, with Accept risk, Suppress and Request verification for both"></picture><figcaption><p>Decide several findings</p></figcaption></figure>

Tick the findings in the queue.

1. How many findings are selected.
2. **Accept risk** for every selected finding.
3. **Suppress** every selected finding until the same date.
4. **Request verification** for every selected finding.

The dialog names how many findings it decides, such as **Suppress until | 2 findings**, and one reason is recorded on each.

## Who can do what

| To | You need |
| --- | --- |
| Accept, suppress, request verification and reopen | `keystone_findings:manage` |
| Read the decisions in a finding's history | `keystone_findings:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **One or more findings changed. Keystone refreshed the current evidence; review it before deciding again.** | A scan or another person changed the finding while the dialog was open. | Read the refreshed evidence and decide again. |
| **Revoke governed rule exceptions before changing their finding decisions.** | A scoped rule exception covers the finding. | Revoke the exception in [Posture Rules](../posture-rules/README.md#add-a-scoped-exception). |
| **Reopen** is not available, with a reason about a rule exception | The finding was decided by a scoped rule exception. | Revoke the exception; the finding reopens when the rules are applied again. |
| **Could not update this finding** | The decision was refused. | Read the reason in the notice. If it does not say what to change, try again, then contact support with the time. |

## Next steps

- [Create a ticket for a finding](create-a-ticket.md)
- [Verify a change](verify-a-change.md)
- [Findings](README.md)
