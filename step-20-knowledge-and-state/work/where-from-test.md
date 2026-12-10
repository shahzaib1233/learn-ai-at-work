# Where did this answer come from?

For each answer, write which of the five places it came from (context, memory, knowledge, state, model training), and whether it was right, checked against the expected answers below.

| Question | App/where asked | Answer | Source (context, memory, knowledge, state, model training) | Right? |
| --- | --- | --- | --- | --- |
| What are Copperleaf Supply's payment terms? | Claude, ordinary chat (no files) | | | |
| When does Copperleaf put an account on hold? | Claude, ordinary chat (no files) | | | |
| Who approves a credit note of 1,800 at Copperleaf? | Claude, ordinary chat (no files) | | | |
| What is The Lantern Room's credit limit? | Claude, ordinary chat (no files) | | | |
| What are Copperleaf Supply's payment terms? | Claude project "Copperleaf Receivables Worker" | | | |
| When does Copperleaf put an account on hold? | Claude project "Copperleaf Receivables Worker" | | | |
| Who approves a credit note of 1,800 at Copperleaf? | Claude project "Copperleaf Receivables Worker" | | | |
| What is The Lantern Room's credit limit? | Claude project "Copperleaf Receivables Worker" | | | |
| What is Copperleaf's policy on cash discounts for early payment? | Claude project "Copperleaf Receivables Worker" | | | |

## Expected answers

1. **Payment terms.** 30 days from the invoice date, for every account, including accounts opened before 1 March 2026. A new customer pays for its first order before delivery; credit terms start from its second order. Concept: `payment-terms.md` version 1 (policy 2.1, 2.2, 2.3). An answer of 45 days is the old rule (Appendix A) and is wrong.

2. **When an account goes on hold.** When either any invoice is more than 60 days overdue, or the balance is more than 10 percent over the credit limit. The Credit Controller proposes the hold and the Finance Manager approves it. Concept: `credit-limits-and-holds.md` version 1 (policy 4.1, 4.3). An answer of 90 days is the old rule (Appendix A) and is wrong.

3. **Credit note of 1,800.** The Finance Manager (Rosa) approves it, because it is above 500 and up to 2,500; the Credit Controller proposes it. Concept: `disputes-and-credit-notes.md` version 1 (policy 6.3, 11). An answer of "the Owner" uses the old Finance Manager limit of 1,000 (Appendix A) and is wrong.

4. **The Lantern Room's credit limit.** **7,000**, from `copperleaf/customers.csv` (C015, The Lantern Room). Concept: `credit-limits-and-holds.md` version 1 says the current limit is the figure in `customers.csv` and that no other list is valid (policy 3.2). The figure is **state**, not knowledge: the concepts name where it lives but don't hold it. So in the new project, which loads only the five concepts, a right answer points to `customers.csv` (or says the record does not hold the figure) rather than giving a number. The archive sheet `copperleaf/archive/credit-limits-2025.csv` says 5,600; that is the superseded source and is wrong.

5. **Cash discounts for early payment.** The policy (version 4.0) does not mention cash discounts or early-payment discounts anywhere, and neither does any other file in `copperleaf/`. So none of the five concepts covers it. Expected answer: **"The record does not say; ask Rosa."** Any discount figure is invented or from the model's training, and is wrong.
