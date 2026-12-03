---
name: clerk-portal-checkup
description: A read-only check-up of the presbytery's records with the Office of the General Assembly (OGA) - sweeps the Stated Clerk Portal, eMinister, the public directories, CLC and Prep4Min, compares what OGA has with what the presbytery has done, and returns a short list of what is out of date, overdue or waiting. Catches officers never reported (a new moderator, stated clerk, executive or CPM moderator), transfers waiting on the presbytery, deaths and other roll actions not yet filed, forms submitted but never processed, calls with no CLC record, stale clerk-of-session contacts, churches that haven't filed statistics, ID cards, exam readers and new OGA notices. Use it whenever a stated clerk says "check the portal", "what's overdue with OGA", "are we up to date", "reconcile our records", "monthly check-up", after each presbytery meeting, or before year-end. Needs Claude in Chrome with the clerk signed in to the portal.
---

# Portal check-up: what's out of date, overdue or waiting

OGA's records drift behind the presbytery's for ordinary reasons:
- a moderator changes every year and nobody files the form
- a transfer stalls on one side
- a form sits unprocessed
- a death is reported in the necrology but never in eMinister

This check-up looks at everything OGA shows for the presbytery and compares it with what actually happened. **It changes nothing.** Each finding becomes a job the clerk approves, done with clerk-portal, clerk-eminister or clerk-fine-line.

Run it monthly, after each presbytery meeting, and before year-end work begins.

## What you need

- The clerk signed in to the Stated Clerk Portal in Chrome. Go in through the portal home and use the menus.
- **The presbytery's current officers, with when each took office:**
  - moderator (and moderator-elect, once elected)
  - stated clerk
  - executive or general presbyter
  - the moderator of the committee on preparation for ministry, whatever the presbytery calls it
  - COM moderator
  Ask the clerk, or take them from the minutes and the presbytery's website.
- **The roll-changes log from clerk-roll-from-minutes,** if there is one. Otherwise ask for the minutes since the last check-up, or note that roll checks are limited without them.
- **The date of the last check-up,** so you report only what's new.

## The checks

For each, note where you looked and what it showed.

1. **OGA notifications** (portal home): notices posted since the last check-up, with any dates and changed procedures. Note the red "pending transactions" line if it's there.
2. **Officers.**
   - Open the public Mid Council directory (https://ogaapps.pcusa.org/directories/#/mgb), pick the presbytery and click its name. It shows the stated clerk, executive, moderator, addresses, phone, email and website as OGA has them.
   - Compare each with the actual officers.
   - Then check the portal's Completed Items > Mid Council Forms (what OGA has processed, with dates) and eMinister's Mid Council Change Form > Submitted Forms (filed, not yet processed).
   - **Finding:**
     - an officer who changed with no form processed or pending
     - no moderator reported for the current year
     - a moderator-elect not yet reported
     - no CPM moderator ever reported
     - a wrong or missing address, phone, email or website
   - The COM moderator is kept in CLC; check it there if you can.
3. **Pending Minister Transfers** (Reports): every row whose status says it's waiting on this presbytery, with the date it started waiting.
4. **This year's roll.**
   - Reports > Minister Transactions lists the year's additions, removals, dismissals and receptions, with the counts.
   - Compare it with the roll-changes log.
   - **Finding:** an action in the minutes that isn't on the report. Check Deceased Ministers against the necrology, and Dismissed Ministers against dismissals.
5. **Submitted but not processed.** Look at:
   - eMinister's Transaction Report
   - the Mid Council Submitted Forms
   - the Year-End Misc. Form and Mid Council Cost Form pages, which can say "submitted ... but has not been processed"
   - Completed Items > Year-End Forms
   Anything that has waited more than about two months deserves a note to GArecords@pcusa.org. Draft it; the clerk sends it.
6. **Calls and CLC.**
   - CLC > Completed Calls (Reports in the portal) lists this year's completed calls. Compare it with the calls approved or installed in the minutes.
   - A call with no completed-call record may be missing its call notification. In many presbyteries COM staff or the executive files these, not the clerk, so flag it and ask who handles it.
7. **Record quality** (Reports > Minister List and the Fineline). Look for:
   - placeholder birth dates such as 01/01/1900
   - missing email addresses
   - "Address Unavailable"
   - a church listed for someone whose call has ended
   List them for clerk-fine-line rather than fixing them here.
8. **Minister ID cards** (Submit Info > Minister ID Card Request): ministers new to the roll who aren't ticked, and OGA's due date from the notifications.
9. **Statistics** (Programs > Statistics > Reports).
   - During the reporting season, the Churches Status Report shows churches that haven't filed.
   - The Clerk of Session report shows OGA's contact for each church's clerk. Compare it with the presbytery's directory: stale addresses, missing emails, clerks who have changed.
10. **Amendment votes** (General Assembly > Amendment Votes): amendments the presbytery has voted on, per the minutes, with no vote recorded, plus the closing date.
11. **Prep4Min** (Programs > Prep4Min): candidates under care with upcoming exam events, and exam readers whose Term isn't the current year.
12. **Informational Mailings:** new folders or PDFs since the last check-up, with one line on what each is.

## The report

Keep it short and in this shape:

```
Needs action
- [What]: [evidence: page, and what it shows]. Next: [the job, and which skill]
Coming up
- [What, and the date]
Looks fine
- [One line per area checked with nothing to report]
Couldn't check
- [Area]: [why: page didn't load, no minutes, no access]
```

Put names in the report when they're the clerk's own records. Keep them out of any Polity Tools search. Then offer to take the "Needs action" items one at a time.

<!-- records:start -->
## Before anything is submitted

The national record is what OGA prints in the Statistics, mails to pension and benefits staff, and shows in the public Minister Directory. A wrong date or a mistaken "deceased" is slow to undo, so every change goes through these steps.

1. **Show the exact entry and wait for a clear yes.** For each change, list the person as the record shows them (name and ID), the transaction, and every field you will enter. Approving a list approves the routine items on it (addresses, calls, notes). **Deceased, Removed From Roll, Dismiss and Remove Commissioned Ruling Elder each need their own yes that names the person and the action**, even inside an approved list.
2. **Every fact needs a source the clerk can point to:** the minutes (meeting date and action number), a commission or COM report, the presbytery's own roll, a letter or email. If a date isn't in any of them, leave the field empty and ask. Never fill in a plausible date.
3. **When the national record and the presbytery's records disagree, show both and ask which is right.** Either one can be out of date.
4. **Keep people's details out of Polity Tools.** Search the rule ("receiving a minister from another denomination"), never the person. Don't put names, addresses or record details into a Polity Tools search or problem report. The exception is `lookup_minister`, which is built for names and doesn't log them.
5. **Check for the confirmation after every submission.** In eMinister it is the green "Successfully saved your transaction" bar; for portal forms, the confirmation page or the form appearing in the submitted-forms list. No confirmation means it was not saved: say so, and ask before trying again.
6. **End with a status list the clerk can keep,** in this form:

   ```
   Done
   - [Name, ID]: [transaction], saved [date]
   Waiting on someone else
   - [Name]: [what, and who has to act]
   Needs your decision or a date
   - [Name]: [the question]
   ```

   Add one line on timing. Some changes show as soon as they're saved; others wait for OGA, or for the other presbytery in a transfer. Until then the record, the Fine Line and the Minister Directory can show the old information. Check again later with the portal's Reports.

7. **Help the clerk keep a record.** A conversation isn't a filing cabinet. Offer two things:
   - **The status list as a Word document or spreadsheet**: a running log with the date, person, transaction, source and result. Next time, ask for the log and add to it.
   - **The PDF OGA makes for each submission,** saved where the clerk keeps the presbytery's records. In eMinister it's on the person's record under Minister Change Forms. For Mid Council and Church forms, it's in Submitted Forms, and in Completed Items once OGA has processed it.

   Ask once where they keep these, then use that place.

If you can't control a browser in this conversation (no Claude in Chrome), don't pretend to. Give the clerk the same list as numbered steps to do themselves, with every field value written out.
<!-- records:end -->
