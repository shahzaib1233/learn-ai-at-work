# KSoR check: concepts against the policy

Source: `copperleaf/policies/credit-and-collections-policy.md`, version 4.0 (effective 1 March 2026, next review February 2027).

How to use this: read each concept sentence against the policy wording beside it, and fill in **Match?** yourself (Yes / No, and what is wrong). Every concept stays `status: draft` until you have checked every line; you approve, not the AI.

Header check for every concept (fill in once per file): type Policy · status draft · version 1 · owner Rosa, Finance Manager · approval empty · effective_from 1 March 2026 · stale_after February 2027 · audience finance-team · nothing from Appendix A.

## 1. payment-terms.md

| Concept sentence | Policy section | Policy wording | Match? |
| --- | --- | --- | --- |
| Copperleaf's standard payment terms are 30 days from the invoice date. | 2.1 | "Our standard payment terms are **30 days from the invoice date**." | |
| From 1 March 2026, the standard terms are 30 days for every account, including accounts opened before that date; customers were told in writing in January 2026. | 2.2 | "From 1 March 2026, the standard terms changed from 45 days to 30 days for every account, including accounts opened before that date. Customers were told in writing in January 2026." (The concept leaves out the old 45 days on purpose; see the note at the end.) | |
| A new customer pays for its first order before delivery. | 2.3 | "A new customer pays for its first order before delivery." | |
| Credit terms start from a new customer's second order, once the credit check in section 3 is complete. | 2.3 | "Credit terms start from its second order, once the credit check in section 3 is complete." | |
| Different terms for one customer need the Owner's written approval and are recorded on the customer's account. | 2.4 | "Different terms for one customer need the Owner's written approval and are recorded on the customer's account." | |
| No account currently has different terms. | 2.4 | "No account currently has different terms." | |

## 2. credit-limits-and-holds.md

| Concept sentence | Policy section | Policy wording | Match? |
| --- | --- | --- | --- |
| Every credit customer has a credit limit: the most it may owe Copperleaf at any time, including invoices not yet due. | 3.1 | "Every credit customer has a credit limit: the most it may owe Copperleaf at any time, including invoices not yet due." | |
| The current limit for each customer is the figure in Copperleaf's customer list (`customers.csv`). | 3.2 | "The current limit for each customer is the figure in Copperleaf's customer list (`customers.csv`)." | |
| No other list, spreadsheet or email is a valid source of credit limits. | 3.2 | "No other list, spreadsheet or email is a valid source of credit limits." | |
| The Finance Manager may set or change a limit up to and including 10,000. | 3.3 | "The Finance Manager may set or change a limit up to and including **10,000**." | |
| A limit above 10,000 needs the Owner's approval as well. | 3.3 | "A limit above 10,000 needs the Owner's approval as well." | |
| For a limit up to 10,000, the Credit Controller proposes and the Finance Manager approves. | 11 | Row "Credit limit up to 10,000": Credit Controller "Propose", Finance Manager "Approve". | |
| For a limit above 10,000, the Credit Controller proposes, the Finance Manager recommends and the Owner approves. | 11 | Row "Credit limit above 10,000": Credit Controller "Propose", Finance Manager "Recommend", Owner "Approve". | |
| Limits are reviewed once a year in February, and at any time a customer pays late twice in three months. | 3.4 | "Limits are reviewed once a year in February, and at any time a customer pays late twice in three months." | |
| An order that would take a customer over its limit is not delivered until the Credit Controller has checked the account and the Finance Manager has approved the order. | 3.5 | "An order that would take a customer over its limit is not delivered until the Credit Controller has checked the account and the Finance Manager has approved the order." | |
| An account is placed on hold when either any invoice is more than 60 days overdue, or the balance is more than 10 percent over the credit limit. | 4.1 | "An account is placed **on hold** when either: any invoice is more than **60 days overdue**, or the balance is more than **10 percent over** the credit limit." | |
| While an account is on hold, no new orders are delivered on credit. | 4.2 | "While an account is on hold, no new orders are delivered on credit." | |
| The Credit Controller proposes a hold, and the Finance Manager approves it. | 4.3, 11 | 4.3: "The Credit Controller proposes a hold. The Finance Manager approves it." 11, row "Place an account on hold": "Propose", "Approve". | |
| For a customer whose limit is above 10,000, the Owner is told the same day. | 4.3, 11 | 4.3: "For a customer whose limit is above 10,000, the Owner is told the same day." 11: Owner "Told (limits above 10,000)". | |
| Only the Finance Manager may lift a hold. | 4.4, 11 | 4.4: "Only the Finance Manager may lift a hold, …" 11, row "Lift a hold": Finance Manager "Approve". | |
| A hold is lifted only when the cause in 4.1 has been cleared or a written payment plan has been agreed. | 4.4 | "… and only when the cause in 4.1 has been cleared or a written payment plan has been agreed." | |

## 3. reminder-schedule.md

| Concept sentence | Policy section | Policy wording | Match? |
| --- | --- | --- | --- |
| Overdue invoices are chased on this schedule, counted in days after the due date. | 5.1 | "Overdue invoices are chased on this schedule, counted in days after the due date:" | |
| Table row: 7 · Friendly reminder email · Credit Controller | 5.1 | "7 \| Friendly reminder email \| Credit Controller" | |
| Table row: 21 · Second reminder, with a statement of the account · Credit Controller | 5.1 | "21 \| Second reminder, with a statement of the account \| Credit Controller" | |
| Table row: 35 · Phone call to the customer's accounts contact · Credit Controller | 5.1 | "35 \| Phone call to the customer's accounts contact \| Credit Controller" | |
| Table row: 45 · Final notice, signed by the Finance Manager · Finance Manager | 5.1 | "45 \| Final notice, signed by the Finance Manager \| Finance Manager" | |
| Pointer: The last stage of the schedule, placing the account on hold, is held in `credit-limits-and-holds.md`. | 5.1, 4.1 | "60 \| Account placed on hold (section 4) \| Finance Manager". The 60-day row is left out here on purpose; the rule is checked in section 2 above (4.1). | |
| For the final notice at 45 days, the Credit Controller drafts it and the Finance Manager signs and sends it. | 11 | Row "Final notice (45 days)": Credit Controller "Draft", Finance Manager "Sign and send". | |
| Reminders are drafted from the approved templates. | 5.2 | "Reminders are drafted from the approved templates …" | |
| Reminders are checked against the ledger before they are sent. | 5.2 | "… and checked against the ledger before they are sent." | |
| A reminder is never sent for an invoice that has been paid or credited. | 5.2 | "A reminder is never sent for an invoice that has been paid, credited or disputed." ("disputed" is left out here on purpose and covered by the pointer below.) | |
| Pointer: For disputed invoices, see `disputes-and-credit-notes.md`. | 5.2, 6.2 | The disputed-invoice part of 5.2, and 6.2. The rule is checked in section 4 below. | |
| No reminder may be sent by any tool automatically. | 5.3 | "No reminder may be sent by any tool automatically." | |
| A person reads and sends every customer message. | 5.3 | "A person reads and sends every customer message." | |

## 4. disputes-and-credit-notes.md

| Concept sentence | Policy section | Policy wording | Match? |
| --- | --- | --- | --- |
| A dispute is logged within 2 working days of the customer raising it, with the invoice number, the reason and the evidence. | 6.1 | "A dispute is logged within **2 working days** of the customer raising it, with the invoice number, the reason and the evidence." | |
| Reminders stop for a disputed invoice until the dispute is settled. | 6.2 | "Reminders stop for a disputed invoice until the dispute is settled." | |
| Other invoices on the same account are still chased. | 6.2 | "Other invoices on the same account are still chased." | |
| The Credit Controller may approve a credit note up to 500. | 6.3, 11 | 6.3: "the Credit Controller, up to **500**;" 11, row "Credit note up to 500": Credit Controller "Approve". | |
| The Finance Manager may approve a credit note up to 2,500. | 6.3, 11 | 6.3: "the Finance Manager, up to **2,500**;" 11, row "Credit note up to 2,500": Finance Manager "Approve". | |
| For a credit note up to 2,500, the Credit Controller proposes and the Finance Manager approves. | 11 | Row "Credit note up to 2,500": Credit Controller "Propose", Finance Manager "Approve". | |
| A credit note above 2,500 is approved by the Owner. | 6.3, 11 | 6.3: "the Owner, above 2,500." 11, row "Credit note above 2,500": Owner "Approve". | |
| For a credit note above 2,500, the Finance Manager recommends and the Owner approves. | 11 | Row "Credit note above 2,500": Finance Manager "Recommend", Owner "Approve". | |
| The policy does not say whether a credit note of exactly 2,500 falls in the Finance Manager's band or the Owner's: the record does not say; ask Rosa. | 6.3, 11 | 6.3: "the Finance Manager, up to **2,500**; the Owner, above 2,500." No wording says whether "up to" includes 2,500 (compare 3.3, which says "up to and including"). Check that the gap is real. | |

## 5. write-off-approval.md

| Concept sentence | Policy section | Policy wording | Match? |
| --- | --- | --- | --- |
| A debt is written off only after at least two documented attempts to collect it. | 7.1 | "A debt is written off only after at least two documented attempts to collect it, …" | |
| A debt is written off only when collection is unlikely. | 7.1 | "… and only when collection is unlikely." | |
| The Finance Manager may approve a write-off up to 250. | 7.2 | "The Finance Manager may approve a write-off up to **250**." | |
| For a write-off up to 250, the Credit Controller proposes and the Finance Manager approves. | 11 | Row "Write-off up to 250": Credit Controller "Propose", Finance Manager "Approve". | |
| Any write-off larger than 250 needs the Owner's approval. | 7.2 | "Any larger write-off needs the Owner's approval." | |
| For a write-off above 250, the Finance Manager recommends and the Owner approves. | 11 | Row "Write-off above 250": Finance Manager "Recommend", Owner "Approve". | |
| The policy does not say whether a write-off of exactly 250 falls in the Finance Manager's band or the Owner's: the record does not say; ask Rosa. | 7.2, 11 | 7.2: "The Finance Manager may approve a write-off up to **250**. Any larger write-off needs the Owner's approval." No wording says whether "up to" includes 250. Check that the gap is real. | |

## Decisions made while splitting

These are the choices made when splitting the policy, as you decided them on 10 December 2026. Check that each concept follows them.

1. **Section 2.2 without the old 45 days.** The policy's own 2.2 says terms "changed from 45 days to 30 days". The concept keeps the rule (30 days, all accounts, including older ones) and leaves the 45 out, so no old figure sits in the knowledge.
2. **Section 11 rows.** The approval table in section 11 adds detail that sections 3 to 7 don't state (who proposes, who recommends). Those rows are in the matching concept, each cited "(11)".
3. **Band edges.** Section 3.3 says "up to and including 10,000", but 6.3 and 7.2 say only "up to" 2,500 and 250. The concepts say the record does not say whether exactly 2,500 or exactly 250 falls in the lower band, and to ask Rosa. Both are open questions 5 and 6 in `role-contract.md`.
4. **Each rule in one place.** The 60-day hold is only in `credit-limits-and-holds.md`; `reminder-schedule.md` has a one-line pointer to it. The stop on reminders for disputed invoices is only in `disputes-and-credit-notes.md`; `reminder-schedule.md` has a one-line pointer to it.
5. **Left out of all five concepts:** section 1 (purpose and scope, including 1.2: tools may only prepare drafts), section 8 (overpayments), section 9 (bank and contact detail changes), section 10 (customer data and AI tools), Appendix A (superseded rules) and Appendix B (definitions of overdue, balance, statement). Appendix B's "balance" matters for the 10 percent hold trigger; 3.1 already says the limit includes invoices not yet due.
6. **Dates in the header.** `effective_from` and `stale_after` are written as the policy writes them ("1 March 2026", "February 2027"); the policy gives no day for the next review.
