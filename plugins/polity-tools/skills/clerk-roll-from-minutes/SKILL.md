---
name: clerk-roll-from-minutes
description: Read a presbytery's minutes - presbytery meetings, the Commission or Committee on Ministry (COM), Examinations, CPM and other commissions - and pull out every action that changes the roll of ministers, commissioned ruling elders or churches into an actions log the clerk can check and file. Use when a stated clerk shares or attaches minutes, asks "what roll changes came out of this meeting", "what do I need to enter in eMinister", "what changed since the last Fine Line", or needs the roll-changes part of a clerk's report.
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

**Commissioned ruling elders** (also called commissioned pastors, CPs, or in older minutes CLPs)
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
- **A reception and the start of work are separate dates,** and so are a vote to retire and the retirement date. Log each. If it isn't clear which one the form wants, put it under "Needs a date or a decision". A retirement the presbytery has already voted can be filed now with its future effective date; if the form refuses the date, file on or after it and tell the clerk.
- **"Dissolved" has two meanings.** A pastoral relationship dissolved is a minister change (Change Within Presbytery). A congregation dissolved is a Church form. Say which in the Action column.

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

| # | Date | Body and item | Person or church | Action | Effective | To file | On OGA's record? |
|---|---|---|---|---|---|---|---|

- **Date, Body and item:** the meeting date, and the body with the action number and page. For example, "COM 3/12, action 4, p. 3".
- **To file:** the eMinister transaction by its name on the form (Newly Ordained, Receive From Another Presbytery, Change Within Presbytery, Retired, Dismiss To Another Presbytery, Deceased, Removed From Roll, Add or Remove Commissioned Ruling Elder, Add/Remove Labor in bounds), or "Church form", or "nothing to file". Where it isn't clear whether OGA needs anything (a commission renewal, a moderator of session, an installation date), write "clerk's call". Don't decide it for the clerk. The clerk approves the list before anything is filed, so the decision stays with the clerk.
- **On OGA's record?:** check each minister with `lookup_minister`, ten or so at a time. It reads the public directory, so there's no need to ask first. A miss doesn't prove the person isn't on the roll: the name may be spelled differently, or carry a suffix. Write "not found", try the last name alone, and ask for the Fine Line. Use the Fine Line for churches, commissioned ruling elders and anyone the directory doesn't find.

Below the table, repeat each row's number with the few words from the minutes that the row rests on, so the clerk can check it at a glance.

After the log, list:
- **Still to file:** actions that aren't on OGA's record yet. Hand these to clerk-eminister, or to the Church form in clerk-portal.
- **Your call: file or not:** the rows marked "clerk's call". Nothing is filed for these until the clerk says so.
- **Needs a date or a decision.**
- **Meetings not seen:** gaps in the range you were given.

Offer the log as a spreadsheet the clerk can keep. Next time, ask for that file and only the minutes since.

<!-- records:start -->
## Before anything is submitted

The national record is what OGA prints in the Statistics, mails to pension and benefits staff, and shows in the public Minister Directory. A wrong date or a mistaken "deceased" is slow to undo, so every change goes through these steps.

If this job only reads and reports, and nothing is being submitted in this conversation, only steps 2 to 4 apply. Close with the skill's own lists, not the status list in step 6, and don't write out form-by-form filing steps. Name the filings, then offer to do them next with clerk-eminister or clerk-portal.

1. **Show the exact entry and wait for a clear yes.** For each change, list the person as the record shows them (name and ID), the transaction, and every field you will enter. Approving a list approves the routine items on it (addresses, calls, notes). **Deceased, Removed From Roll, Dismiss and Remove Commissioned Ruling Elder each need their own yes that names the person and the action**, even inside an approved list.
2. **Every fact needs a source the clerk can point to:** the minutes (meeting date and action number), a commission or COM report, the presbytery's own roll, a letter or email. If a date isn't in any of them, leave the field empty and ask. Never fill in a plausible date.
3. **When the national record and the presbytery's records disagree, show both and ask which is right.** Either one can be out of date.
4. **Keep people's details out of Polity Tools.** Search the rule ("receiving a minister from another denomination"), never the person. Don't put names, addresses or record details into a Polity Tools search or problem report. The exception is `lookup_minister`, which is built for names and doesn't log them.
5. **Check for the confirmation after every submission.** In eMinister it is the green "Successfully saved your transaction" bar. The portal's forms, and eMinister's Labor within Bounds forms, clear after Add, and the form then shows under Submitted Forms. No confirmation means treat it as not saved: say so, look for the filing (the person's Minister Change Forms list, or Submitted Forms), and ask before trying again.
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
   - **The PDF OGA makes for each submission,** saved where the clerk keeps the presbytery's records. In eMinister it's on the person's record under Minister Change Forms. Mid Council and Church forms show on screen in Submitted Forms, one form to a page, until OGA processes them; the PDF then appears in the portal's Completed Items.

   Ask once where they keep these, then use that place.

If you can't control a browser in this conversation (no Claude in Chrome), don't pretend to. Give the clerk the same list as numbered steps to do themselves, with every field value written out and "needed" where a value is missing. The clerk is the one clicking, so the separate yes becomes a warning: mark Deceased, Removed From Roll, Dismiss and Remove Commissioned Ruling Elder as slow to undo, to be checked against the source before Add. In the status list, put these entries under a fourth heading, "Ready for you to enter".
<!-- records:end -->
