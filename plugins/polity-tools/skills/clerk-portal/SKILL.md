---
name: clerk-portal
description: Work in the PC(USA) Stated Clerk Portal (ogaapps.pcusa.org/portal) and the systems it links to - reading OGA's notifications and deadlines, the Reports (Fineline, Pending Minister Transfers, minister transactions), church and mid council change forms, presbytery and CPM moderator changes, amendment vote reporting, statistics and the year-end Misc. and Mid Council Cost forms, minister ID cards, Prep4Min exam readers, the public directories, and Church Leadership Connection (CLC) job searches. Use it whenever a stated clerk mentions the portal, OGA deadlines or notifications, a church change form, reporting amendment votes, which churches haven't filed statistics, church EINs, minister ID cards, exam readers, the COM or CPM moderator, CLC, or "find stated clerk / pastor openings". Minister record changes go to the clerk-eminister skill. Driving the portal needs Claude in Chrome with the clerk signed in; without it, give the clerk the steps.
---

# The Stated Clerk Portal

The portal (https://ogaapps.pcusa.org/portal/) is where a presbytery's stated clerk reports to the Office of the General Assembly and reads what OGA sends back. The clerk signs in themselves. Never type a password; if a sign-in page appears, ask them to sign in. Read freely. Anything that submits, saves or uploads gets the clerk's yes first.

## Read the notifications first

The home page lists OGA's notifications, newest first: season dates, changed procedures, support contacts. A red line near the top means pending transactions are waiting on the presbytery; it links to them. When the clerk asks what's due, or before any year-end work, read the notifications and quote the dates OGA gives. They change every year, and the latest notice overrides older ones and this skill. For the usual rhythm of the year, Polity Tools has `clerks_calendar`. OGA support is GArecords@pcusa.org.

## Menu map (2026)

- **General Assembly:** GA Overtures and GA Commissioners (both open PC-Biz), Amendment Votes.
- **Programs:**
  - eMinister: use the clerk-eminister skill.
  - Statistics.
  - CLC.
  - Prep4Min.
  - Equip.
- **Informational Mailings:** OGA's folders of PDFs, such as the winter and spring summaries, minister transactions and minister ID cards.
- **Completed Items:** Church Forms, Minister Forms (completed dismissals), Mid Council Forms, Year-End Forms (what OGA has received: Minister Summary, Church Summary, Misc. Form, Mid Council Cost Form, Statistics), Misc. Forms.
- **Submit Info:**
  - Church.
  - Mid Council.
  - Year-End Mid Council Cost Form.
  - Year-End Misc. Form.
  - Presbytery Moderator, CPM Moderator, and COM Moderator (the COM one is in CLC).
  - Misc. Info (where OGA asks for uploads).
  - Minister ID Card Request.
- **Reports:**
  - Pending Minister Transfers (who is waiting on whom, with a link to the eMinister form).
  - eMinister Transaction Report and Minister Transactions.
  - Fineline (see clerk-fine-line).
  - Minister List, Dismissed Ministers, Deceased Ministers.
  - CLC Completed Calls.
- **Directories:** Minister, Church and Mid Council. These are public, at https://ogaapps.pcusa.org/directories/.

If a page won't load, go back to the portal home and use the menu rather than typing an address.

## Common jobs

**Church changes** (Submit Info > Church): a new name or mailing address, a dissolution, merger or dismissal, or a new clerk of session. Read the form's fields first. Fill each one from the clerk's source (the minutes, or the church's own notice), show the clerk the entry, and submit only on their yes. Completed Items > Church Forms shows what went in.

**Moderators** (Submit Info): Presbytery Moderator and CPM Moderator are portal forms. The COM moderator is entered in CLC.

**Amendment votes** (General Assembly > Amendment Votes): enter the presbytery's vote on each proposed amendment from the minutes of the meeting that voted. Show the clerk the numbers before saving. The notifications give the closing date. For neutral summaries of the amendments themselves, use clerk-ga-season.

**Statistics** (Programs > Statistics, then Reports):
- **Churches Status Report** shows which congregations have and haven't filed. During the church season, offer to draft a reminder to the clerks of session who haven't filed. Draft it only; the clerk sends it.
- **Presbytery Download** gives the church table, including EINs.
- Other reports: Clerk of Session, Church Passwords, Individual Church Report, Presbytery Totals, and the summaries (membership, finance and others).
- Presbyteries can enter statistics for churches that missed the deadline until the presbytery deadline.

**Year-end forms**: Misc. Form and Mid Council Cost Form are under Submit Info. Check Completed Items > Year-End Forms for what OGA shows as received. For the Minister and Church Summaries, use clerk-fine-line.

**Minister ID cards**: the clerk selects names by OGA's date (Submit Info > Minister ID Card Request). OGA then posts a PDF in Informational Mailings. Remind the clerk to print at 100%, not "fit to page".

**Exam readers** (Programs > Prep4Min, then View Readers): presbyteries report ruling and teaching elders to read the standard ordination exams.
- For someone who has read before, don't create a new account. Update their contact details and set the **Term** field to the current year.
- A reader whose Term doesn't match the cycle gets no confirmation or training email.

**GA links**: the portal's PC-Biz links carry a sign-in token. Open them from the menu, and never copy them into a message or document.

## CLC: Church Leadership Connection

CLC (https://clc.pcusa.org/, Programs > CLC) signs the clerk in from the portal session. The header shows their name and presbytery; if it says "Sign Up" instead, open the opportunity search page once and it signs them in.

- **Opportunity search** (jobs): filter by position type, state, presbytery, employment type and size. The page is slow, so wait for results. Each opening has an MDP (ministry discernment position) at https://clc.pcusa.org/mdp/[id]/view/. Read it for hours, salary, housing and remote or location language.
- Part-time and remote stated clerk positions are often posted only on the Association of Stated Clerks list, not in CLC.
- If you can run JavaScript in the page, a faster route through CLC's own data service is in references/clc.md.

<!-- records:start -->
## Before anything is submitted

The national record is what OGA prints in the Statistics, mails to pension and benefits staff, and shows in the public Minister Directory. A wrong date or a mistaken "deceased" is slow to undo, so every change goes through these steps.

1. **Show the exact entry and wait for a clear yes.** For each change, list the person as the record shows them (name and ID), the transaction, and every field you will enter. Approving a list approves the routine items on it (addresses, calls, notes). **Deceased, Removed From Roll, Dismiss and Remove Commissioned Ruling Elder each need their own yes that names the person and the action**, even inside an approved list.
2. **Every fact needs a source the clerk can point to:** the minutes (meeting date and action number), a commission or COM report, the presbytery's own roll, a letter or email. If a date isn't in any of them, leave the field empty and ask. Never fill in a plausible date.
3. **When the national record and the presbytery's records disagree, show both and ask which is right.** Either one can be out of date.
4. **Keep people's details out of Polity Tools.** Search the rule ("receiving a minister from another denomination"), never the person. Don't put names, addresses or record details into a Polity Tools search or problem report.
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

If you can't control a browser in this conversation (no Claude in Chrome), don't pretend to. Give the clerk the same list as numbered steps to do themselves, with every field value written out.
<!-- records:end -->
