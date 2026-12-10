# Copies to refresh if the reminder-schedule rule changes

If Rosa changes the reminder schedule (for example, the 7-day reminder becomes 10 days), the change is made once, as a new version of `ksor/reminder-schedule.md`. Every copy below then holds the old rule and must be refreshed, or removed, and checked.

Searched: the whole repo, for the schedule's numbers and wording (7 / 21 / 35 / 45 / 60 days, "friendly reminder", "reminder schedule", "final notice") and for policy 5.1. Searched on 10 December 2026.

## Copies that are yours to refresh

| Copy | Where | What it holds | Exists now? |
| --- | --- | --- | --- |
| The KSoR concept (the official record) | `step-20-knowledge-and-state/work/ksor/reminder-schedule.md` | The schedule's 7, 21, 35 and 45-day stages and 5.2 to 5.3, with one-line pointers to the holds and disputes concepts | Yes (version 1, draft). Make a new version; mark the old one deprecated with a pointer |
| Related concepts (only if the change touches their part) | `step-20-knowledge-and-state/work/ksor/credit-limits-and-holds.md` (the 60-day hold, 4.1) and `step-20-knowledge-and-state/work/ksor/disputes-and-credit-notes.md` (no reminders on disputed invoices, 6.2) | Each rule lives only here; `reminder-schedule.md` only points to them | Yes. Change them only if the hold stage or the dispute stop changes; check the pointers still fit if a concept is renamed |
| Project knowledge, uploaded project | Claude project "Copperleaf Receivables Worker" → knowledge → `reminder-schedule.md` | An uploaded copy of the concept | Not yet (set up in instruction 5). Replace the file, update "Concept versions loaded" in `project-setup.md` |
| Project knowledge, connected project | Google Drive folder connected to "Copperleaf Receivables Worker (connected)" → `reminder-schedule.md` | The concept as it sits in Drive | Not yet (instruction 7a). Put the new version in the folder and remove the old one from it |
| Project instructions | `step-20-knowledge-and-state/work/project-setup.md` ("Instructions") and the project's instructions in Claude | No numbers, only "the five approved concepts … cite the concept and its version". Needs no rewording, but check it still matches if a concept is renamed | Yes |
| Concept versions table | `step-20-knowledge-and-state/work/project-setup.md` ("Concept versions loaded") | The version of `reminder-schedule.md` loaded | Yes. Update the version and approval |
| The line-by-line check | `step-20-knowledge-and-state/work/ksor-check.md` (section 3, and sections 2 and 4 for the hold and dispute rules) | Every row of the 5.1 table, quoted, and the two pointers | Yes. Redo the rows that change |
| Step 10 summary | `step-10-markdown/work/credit-policy-summary.md` (and `step-10-markdown/work/chatgpt-summary.md`, `policy-check.md` if made) | Section 5 of the policy, summarised | **Not in the repo** (step 10 not done). If you make it, it is a copy |
| Step 6 skill | `step-06-shared-worker/work/skills/copperleaf-reminder-drafting/SKILL.md`, and the copy installed in Claude under Settings → Plugins | The reminder stages it drafts to | **Not in the repo** (step 6 not done). If it exists in your Claude settings, it is a copy |
| Step 7 month-end skill | `step-07-month-end-setup/work/month-end/skill/copperleaf-month-end/SKILL.md` | May list reminders due | **Not in the repo** (step 7 not done) |
| Role contract | `step-20-knowledge-and-state/work/role-contract.md`, section 4, row "Draft a reminder (7 and 21 days)" | The 7 and 21 days | Yes |
| Authority envelope | `step-20-knowledge-and-state/work/authority-envelope.md`, rows "Draft a reminder (7 and 21 days)" and "Draft a final notice (45 days)" | "7 days overdue: friendly reminder. 21 days: second reminder with a statement (5.1)" and the 45-day final notice | Yes |
| Brief | `step-20-knowledge-and-state/work/brief.md` | Refers to "the reminders due" and policy 5.2 / 6.2 by section; no numbers | Yes. Check only |
| Step 19 originals | `step-19-authority-envelope/work/role-contract.md`, `authority-envelope.md`, `brief.md` | Same as the step 20 copies above | Yes. These are a finished step's record; leave them as they were, but don't load them anywhere |
| Claude memory | Settings → Your Claude → Memory | Anything it saved about the reminder schedule | Check in instruction 7 (rules shouldn't be in memory at all) |
| Old chats and threads | This bootcamp project's chats, and any chat where the schedule was discussed | Earlier answers quoting the schedule | Can't be refreshed; don't reuse them as a source |

## The source the concept came from

| Copy | Where | Note |
| --- | --- | --- |
| The policy | `copperleaf/policies/credit-and-collections-policy.md`, section 5.1 (and the "Final notice (45 days)" row of section 11) | The client's document, not yours to edit. If the rule really changed, Rosa issues a new policy version; until then the policy and a changed concept disagree, so note it |

## Copies in bootcamp-owned files (not yours to change)

These hold the schedule as worked examples. They are the bootcamp's files, so don't edit them, and don't load them into the project:

- `step-03-behind-the-screen/README.md`: the expected reminder list (7, 21, 35, 45 days)
- `step-05-overnight-client-job/README.md`: "No reminder for an invoice under 7 days overdue"
- `step-23-when-it-goes-wrong/failed-run/output.md`: a reminder table using the 7 / 21 / 35 / 45-day stages
