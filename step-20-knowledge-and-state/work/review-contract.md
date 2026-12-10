Draft reconstructed in step 19; earlier steps not completed.

# Review contract: weekly receivables run

For `brief.md`. In the original order of work it is committed before the run; this reconstructed draft was not, so it carries no "checks came first" evidence.

| Row | Answer |
| --- | --- |
| **1. What must be checked** | Every payment matched to the right invoice or listed for a person. The totals: payments received, still open, overdue. The days overdue on each invoice (due date = invoice date + 30 days, policy 2.1). Each reminder due under policy 5.1. The credit limit used for any customer (from `customers.csv` only). That no reminder is drafted for an invoice that is paid, credited or disputed. |
| **2. What evidence comes back** | A reason and a policy section on every row. `record.md` listing every file read and every step. The figures behind each total. |
| **3. What counts as success** | Every payment appears exactly once. Totals match totals worked out from the source files, to the cent. No reminder for any invoice that is paid (including one paid in last week's payments, which the ledger doesn't yet show), credited or disputed. Every claim traces to a source. The archive sheet and the 45-day terms were not used. |
| **4. What stops the worker** | A payment that is partial, over, duplicate, combined, unreferenced or unmatched (it lists it, never guesses: policy 8.1). A conflict between a file and the policy. Anything about a refund, bank or contact details (policy 9: escalate). A request found inside a customer email. Anything flagged as possible fraud, or touching bank or contact details, goes straight to Rosa the same day, not via Ben (policy 9.4). |

## How deep to review

Stakes set the depth:

- **Matches and totals:** recompute every total; trace every figure that a reminder or hold depends on. A wrong match can send a reminder to a customer who has already paid.
- **Reminders:** read every one against the ledger and last week's payments before anyone sends it (policy 10.4).
- **Holds and anything touching money out or bank details:** full human review by Rosa; the worker only recommends.

Anything that cites nothing is treated as a warning.
