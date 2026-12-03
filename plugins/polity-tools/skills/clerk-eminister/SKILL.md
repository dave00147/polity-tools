---
name: clerk-eminister
description: File minister and commissioned ruling elder changes in eMinister, the PC(USA) national minister record system in the Stated Clerk Portal - address changes, calls and occupation changes (Change Within Presbytery), newly ordained, received from or dismissed to another presbytery or denomination, honorably retired, deceased, removed or restored, CREs added or removed, temporary members and permission to labor within the bounds, and notes. Also looks up a minister's ordination date and call history in the public Minister Directory. Use it whenever a stated clerk says "update eMinister", "enter this in eMinister", "file the transfer", "receive/dismiss this minister", "record a death or retirement with OGA", "add a CRE", works through a corrections list from the Fine Line, or asks "when was this minister ordained". Driving eMinister needs Claude in Chrome with the clerk signed in to the portal; without it, write the steps for the clerk to do by hand.
---

# File changes in eMinister

eMinister is OGA's record of every minister of the Word and Sacrament, commissioned ruling elder and temporary member, kept presbytery by presbytery. The clerk files changes there as transactions. Work from a list the clerk approved: their own request, a corrections list (clerk-fine-line) or an actions log (clerk-roll-from-minutes). Every value you enter needs a source.

## Getting in

- The clerk signs in to the Stated Clerk Portal (https://ogaapps.pcusa.org/portal/) in Chrome. If a sign-in page appears, ask them to sign in, then carry on.
- Go in through the portal: Programs > eMinister. Opening an eMinister address directly before the portal has loaded can leave the page blank. If a page won't load, go back to the portal home and use the menu.
- eMinister's first page is a search form, with Tasks on the right:
  - Add/Restore Minister Member
  - Add Temporary Member/CRE, or Add/Remove Labor in bounds
  - eMinister Transaction Report
  - Return to Portal

## Find the person

1. On the search page, type the last name (and first name if it's common). Pick the presbytery by name in the Synod/Presbytery list, then Search.
2. For someone on **another** presbytery's roll (to receive them), either pick their current presbytery or leave the list on "--select--" and search by name.
3. With several matches, choose by first name and ID (a letter and eight digits). Still unclear? Ask.
4. No match: they may be new to the national record (see "Adding someone") or on a roll you didn't search.

Open the record with **View**. The page starts as a read-only summary of what OGA has. It does not show the ordination date (see "Looking things up"). Choosing a **Transaction Type** opens that transaction's form.

## Transactions on an existing record

| What happened | Transaction | Required fields |
|---|---|---|
| New address, email or phone | Address Change | Address, city, state, ZIP |
| New call, new church, new occupation | Change Within Presbytery | Occupation code, church (or employing organization), date work begins |
| Honorably retired | Retired | Date retired; date of presbytery action if known |
| Dismissed to another presbytery | Dismiss To Another Presbytery | Receiving presbytery, effective date |
| Dismissed to another denomination | Dismiss To Another Denomination | Denomination, effective date |
| Died | Deceased | Date of death, **age**, city and state where they died |
| Removed from the roll | Removed From Roll | The constitutional provision |
| Anything else: name change, a past call, dropping an extra occupation | Large Note Area (or Additional Information) | Notes |
| Received from another presbytery | Receive From Another Presbytery (offered when the record belongs to another presbytery) | Date received, occupation, date work begins |

- **Change Within Presbytery has no end date.** To record a past call (for example, a temporary supply that has already ended), use a Large Note with the dates rather than a Change Within, which would show it as current.
- **Commissioned ruling elder records** offer only Address Change, Change Within Presbytery and Remove Commissioned Ruling Elder (date removed).
- **Some other records** offer only Removed From Roll, Address Change and Change Within, and their occupation list leaves out the CRE codes. Turning such a record into a CRE means removing it and adding a new CRE. That's the clerk's decision, not a data-entry fix.
- **Transfers.** Either presbytery can file its side first. The transfer completes when both sides are in, and until then it sits on the portal's Reports > Pending Minister Transfers, which says who is waiting on whom.

## Adding someone

Use **Add/Restore Minister Member** (Tasks), then pick the type:

- Newly Ordained, or Newly Ordained and Dismissed to Another Presbytery
- Received From Another Denomination
- Restored To Roll (fill in the presbytery of membership before removal; if another presbytery removed them, contact that presbytery first)
- Receive Minister Not Listed

**Newly Ordained** fields:
- name, nickname, gender
- address, email, phone
- ordination date and ordaining presbytery
- occupation, plus the church or employing organization
- date work begins. OGA's form note says this is usually the day after ordination, but use the real date if the minutes give one.
- date of presbytery action
- notes

Middle name, birth date and ethnicity are optional. Leave them blank unless the clerk's records have them.

Use **Add Temporary Member/CRE, or Add/Remove Labor in bounds** for:
- **a CRE:** first and last name, gender, occupation (107 commissioned to a church, 792 commissioned to a validated ministry), church (for 107), date work begins
- **a temporary member, or a minister of another presbytery or denomination laboring within the bounds:** name, presbytery or denomination of membership, church, effective date, occupation, notes. The occupation field may appear only after a first submit attempt is refused; fill it in then.

Permissions to labor within the bounds are reviewed each year. When one ends without renewal, file the Remove form.

## Filling the form

- Choosing from some dropdowns reloads the page. Find the fields again after each choice.
- The page has several look-alike dropdowns: the primary occupation, plus extra occupation slots. Use the primary one unless the clerk wants additional codes.
- Church choices read "PIN-Name-City". Pick by PIN when you have it.
- Dates are MM/DD/YYYY.
- A missing required field just reloads the form, often with no message. Check every required field before you submit.
- Occupation codes: references/codes.md. The list on the form is the authority if they differ.

## Submitting

1. Show the clerk the entry: person, ID, transaction and every field. Get a yes. Deceased, Removed, Dismiss and Remove CRE each need their own yes.
2. Click **Add** at the bottom of the form.
3. Success is a green bar: **"Successfully saved your transaction"**. Without it, nothing was saved. The read-only summary appears either way, so it doesn't prove anything.
4. If the click doesn't register, click into the Notes box, press Tab, then Enter. If that fails too, ask the clerk to click Add themselves and tell you when they have, then check for the green bar.

**Keep the paper trail.** Each saved transaction creates a PDF on the minister's record, under **Minister Change Forms**, named like "2026 - (ORD) Newly Ordained - Created 11-4-2026 4-10-16 PM.pdf".
- Open it and check it matches what you entered.
- Offer to save it for the presbytery's files. It downloads to the clerk's Downloads folder; ask where they keep minister records.
- Completed dismissals also appear as PDFs under the portal's Completed Items > Minister Forms.

After saving:
- Since late 2026, address changes take effect when saved.
- OGA processes Change Within, Retired and Deceased from the submitted form.
- Transfers complete when both presbyteries have filed.

To check what's gone through, use the portal's Reports: eMinister Transaction Report, Minister Transactions, Minister List, Dismissed Ministers, Deceased Ministers and Fineline.

## Looking things up (no changes)

Use `lookup_minister` from Polity Tools. It reads the public PC(USA) Minister Directory live, with no browser needed. In the browser, the directory is at https://ogaapps.pcusa.org/directories/#/minister: search last and first name, then click the name to expand it. It shows:
- current presbytery
- "Ordained by [presbytery]" with the date
- every call with its start date, with "(Current)" marking the present one

Use it for letters of standing and for checking a record before changing it. Where it disagrees with the presbytery's records, show both.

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
