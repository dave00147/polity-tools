---
name: clerk-roll-from-minutes
description: Read a presbytery's minutes - presbytery meetings, the Commission or Committee on Ministry (COM), Examinations, the Committee on Preparation for Ministry, and administrative or other commissions - and pull out every action that changes the roll of ministers, commissioned ruling elders or churches, with dates and action numbers, into an actions log the clerk can check and file. Use it whenever a stated clerk shares or attaches minutes, asks "what roll changes came out of this meeting", "what do I need to enter in eMinister", "what changed since the last Fine Line", needs the roll-changes part of a clerk's report, or before proofing the Fine Line or filing eMinister changes. Ask for the minutes whenever roll work needs dates and sources you don't have.
---

# Find the roll changes in the minutes

Almost every change to the roll starts as an action in somebody's minutes. Examples: COM approving a call, a commission ordaining someone, the presbytery receiving a minister, a necrology report. The national record is only as good as the clerk's filing of those actions. This skill reads the minutes and lists every roll action with its date and source, so nothing gets filed from memory.

## Ask for the minutes

Ask whenever roll work needs dates and sources you don't have. That covers:
- proofing the Fine Line
- filing in eMinister
- the year-end summaries
- the roll-changes part of a clerk's report
- a minister's call history

Ask once, and be specific:

> To find the roll changes I need the minutes since [the last time the roll was proofed, or January 1 for year-end]: presbytery meetings, COM, Examinations, CPM, and any commission that ordained, installed, received or dissolved. You can attach PDFs or Word files, paste the text, or give me the web page where they're posted.

- Take what the clerk has, and note which meetings are missing.
- If the presbytery posts minutes on its website and you can use the browser, read them there.
- If the clerk keeps the minutes in a Claude Project, they're already available. Say so, so they know for next time.
- For year-end, also ask for the first meetings of the new year. Actions taken in December are often reported in January.

## What to pull out

**Ministers**
- Ordained: the date, the body or commission that ordained, and the call they were ordained to.
- Received from another presbytery or denomination: the date the examination was sustained, and the effective date.
- Dismissed to another presbytery or denomination, and to whom. These are often effective "upon reception".
- Honorably retired: the effective date and the date of the action.
- Deceased: the date of death, from the necrology report or a notice.
- Call approved, installed, or pastoral relationship dissolved: the dates, and which church.
- Temporary relationships (stated supply, interim, temporary pastor): the start and end dates, and any renewals.
- Validated ministry approved or ended; member at large.
- Permission to labor within the bounds (a member of another presbytery or denomination serving here): the dates and renewals.
- Removed, renounced jurisdiction, restored, or set aside.

**Commissioned ruling elders**
- Commissioned: the church or ministry, and the term.
- Renewed.
- Ended, including when a new pastor or moderator took over.

**Churches**
- Organized, received, dismissed, dissolved, merged or united, or renamed.
- New mailing address.
- An administrative commission appointed.
- A moderator of session appointed for a vacant church. This isn't a roll change, but clerks track it.

Skip candidates and inquirers. They aren't on the minister roll until they're ordained.

## Read carefully

- **Approval date and effective date are different things.** Record both when the minutes give both. If only the meeting date appears, say "effective date not stated". Never assume one equals the other.
- **COM may act with full power or only recommend.** Which one depends on the presbytery's manual. Note which. If COM recommended and you don't have the presbytery minutes where the action was taken, flag it.
- **Consent agendas approve items as a group.** Read the list of items, not just the motion that approved them.
- **Necrology reports** often list several deaths at once, sometimes long after the date of death.
- **Corrections in later minutes** override earlier ones. Note both.

## Confidentiality

COM and commission minutes can contain executive-session and personnel matters. Take only the roll action and its date. Leave out:
- health
- conflict
- pay
- discipline details
- anything the minutes mark as confidential

If a roll change comes out of a judicial or confidential matter, record only the action (for example, "removed from roll") and mark it confidential. Don't put names or other details from the minutes into Polity Tools searches.

## The actions log

One row per action, sorted by date:

| Date | Body and item | Person or church | Action | Effective | To file | On OGA's record? |
|---|---|---|---|---|---|---|

- **Date, Body and item:** the meeting date, and the body with the action number and page. For example, "COM 8/13, action 4, p. 3".
- **To file:** the eMinister transaction, or "Church form", or "nothing to file".
- **On OGA's record?:** check each minister with `lookup_minister`. It reads the public directory, so there's no need to ask first. Use the Fine Line for churches and anyone the directory doesn't find. This also settles whether someone is a member of this presbytery or another.

Under each row, quote the few words from the minutes that the row rests on, so the clerk can check it at a glance.

After the log, list:
- **Still to file:** actions that aren't on OGA's record yet. Hand these to clerk-eminister, or to the Church form in clerk-portal.
- **Needs a date or a decision.**
- **Meetings not seen:** gaps in the range you were given.

Offer the log as a spreadsheet the clerk can keep. Next time, ask for that file and only the minutes since.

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
