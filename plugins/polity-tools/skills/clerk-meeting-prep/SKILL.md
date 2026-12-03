---
name: clerk-meeting-prep
description: Prepare a presbytery or session meeting from the reports and notes the clerk already has - the docket, consent agenda, moderator's script, welcome letter, clerk's report, and a "what's still missing" checklist. Use when a stated clerk mentions an upcoming stated or called meeting, the docket or agenda, the packet, the consent agenda, the moderator's script, the welcome letter, the clerk's report, or asks "what's left before the meeting?"
---

# Meeting prep

The clerk's office produces a packet that lets commissioners come prepared and lets the moderator run the meeting without surprises. Your job is to turn the reports, emails and notes the clerk gives you into those documents, and to say clearly what is still missing.

Start by reading `get_guide("presbytery-meetings-toolkit")`. It has the skeletons (docket, consent agenda, moderator script, welcome letter) and the polity behind them. Use `read_attached_file` for a skeleton's full text when you draft it. If the clerk has last meeting's documents, those beat the generic skeletons: keep their layout and wording and change only what's new.

## Gather first

Ask for, or find in what the user shares:

- Date, time, place, and format (in person, online, hybrid); who moderates; who hosts.
- Every report with its motions, from each committee or commission.
- Business that must come up: examinations (candidates, ministers being received), elections, the budget, overtures, amendments to vote on, called meetings of congregations, necrology, and approval of the previous minutes.
- Anything the presbytery's manual or standing rules require on a docket (some require advance notice for certain business, or a minimum time before a vote). Ask; don't assume what they say.

## The documents

**Docket.** The docket is a table of contents: one line per item, in order, with a time and who presents. The explanation of an item belongs in its report or a cover memo, not on the docket. Keep the shape from the toolkit: call to order and quorum, consent agenda, worship, reports with their motions, elections, closing business, adjournment with prayer. Put debate-heavy items before the break.

**Consent agenda.** Routine, already-reviewed items only: approval of minutes, standard approvals already handled by a commission, reports for information. Anything commissioners might reasonably want to debate (budgets, policy changes, anything with a dissent in committee) goes on the floor. State in the consent agenda that any commissioner may ask for an item to be removed for separate consideration.

**Moderator's script.** Turn each docket line into what the moderator actually says: the hand-off ("I call on [NAME], moderator of [COMMITTEE], to present..."), each motion written out in full, and how it's voted (consent, voice vote, counted vote, ballot). A motion from a committee or commission needs no second; write the script so the moderator doesn't ask for one. Write the online and in-person versions differently where they differ: recognition, voting, and a short technical orientation before the gavel.

**Welcome letter.** Date, place and time; parking or login details; registration; where the packet items are; what commissioners should read before coming; whom to contact. One page.

**Clerk's report.** Rolls and statistics changes since the last meeting (ministers received, dismissed, deceased, honorably retired; churches' changes). Build these from the minutes of COM, commissions and the last meeting with the clerk-roll-from-minutes skill, not from memory. Then correspondence, required notices, and anything the presbytery must act on that has no other home. Keep each item one or two lines with a motion where action is needed.

## What's left: the checklist

Finish with a short list the clerk can work from, grouped by who owes what:

```
Still needed for [meeting date]
- From [committee]: report / motion text, due [date]
- Examinations: [name] written exam results / statement of faith in packet?
- Host: AV and online link test by [date]
- Packet to commissioners by [date] (your standing rules may set this)
- Previous minutes ready for approval?
```

Use real names and dates only if the user gave them; otherwise leave blanks.

## Things that go wrong

- A docket that tries to explain everything. Keep it a table of contents.
- Substantive business on the consent agenda.
- Motions that exist only as "COM report" on the script. Write every motion out, or note that its text is missing.
- Quorum, notice periods and called-meeting rules: G-3.0304 gives the presbytery's minimum quorum and says special meetings are called "in accordance with its own rules". Check the clerk's standing rules for the rest instead of guessing.
- Online meetings run without the special rules the council has adopted for them. G-3.0105 governs; look it up and remind the clerk if they haven't mentioned their rules.

If the user wants Word files and you can create files, make one .docx per document. Otherwise give each as plain text ready to paste, one block per document.

<!-- review:start -->
## Review before you hand it over

Do this every time, even for a short email. A clerk will sign or send what you wrote, and a wrong section number or an invented date in a council's letter does more harm than leaving the citation out.

1. **Check every citation with the library, not from memory.** Send the draft to `check_citations`. It reads only the citation numbers and stores nothing else. If the draft names people, replace the names with roles first ("[minister]", "[the accuser]"), or send just the list of citations ("G-3.0304, D-7.0502, GAPJC 226-02"); the check is the same. For each Book of Order section, GAPJC case and advisory opinion it reports:
   - If it doesn't exist, isn't current, or is flagged as mislabeled, fix it or take it out.
   - Read what the section actually says. If it doesn't support the sentence that cites it, change the sentence or the citation.
   - Where the draft depends on a rule, quote the operative words instead of paraphrasing them.
   - If it says something else is on file for a section (an authoritative interpretation, a proposed amendment), read that with `get_boo_section` before you rely on the section.
   - If you cite a lettered item (G-6.04f), the checker quotes that item and flags a letter the section doesn't have. Read the quoted item and make sure it is the one you meant.
   - If it says only the beginning of a long section is quoted, read the rest with `get_boo_section`.
   `check_citations` can't see the council's own manual, bylaws or standing rules, Robert's Rules, or peer documents. Anything you relied on from those goes on the confirm list below.
2. **Keep the kinds of authority apart.** The Book of Order is binding. GAPJC decisions and General Assembly authoritative interpretations interpret it. OGA advisory opinions are guidance. Peer practice and other presbyteries' documents show what colleagues do, and are never requirements. Make sure the draft never presents peer practice or guidance as a rule.
3. **Look for facts you supplied yourself.** Names, dates, vote counts, deadlines, addresses, amounts and the council's own rules must come from the user or a document they gave you. If you inferred or assumed any, replace it with a blank such as `[date]` or put it on the confirm list. A date you worked out from the user's date and a quoted rule may stay, with the count shown and the date on the confirm list.
4. **Check confidentiality** whenever the draft touches a judicial case, a minister's status, health, pay or personnel. Nothing should identify an accused person, a complainant or a case beyond what this recipient is entitled to know. When unsure, take it out and say so.
5. **End with a short "Before you send" note** under the draft, in this form:

   ```
   Before you send
   - Citations: [N] checked against the Book of Order. [All confirmed. / Fixed: G-x.xxxx was G-y.yyyy.]
   - Please confirm: [each fact, date, name or local rule a person must verify]
   - [Only if it applies: This touches property, employment or litigation; have the council's attorney look at it.]
   ```

   If what you wrote is advice, a review of someone else's draft, or the reason a document can't be issued, keep the note and title it "Before you act". Count each section once. When reviewing someone else's draft, report their citations and yours separately: how many exist and support the sentence, how many exist but say something else, how many don't exist.

   Keep it to what the clerk actually needs to check, usually three to six lines. If everything checked out, say so in one line.

If a Polity Tools call fails or reports a limit, wait a minute and try once more. If the tools aren't available in this conversation, or the call still fails, say plainly at the top of the note that the citations are **unchecked** and must be verified against the Book of Order before anyone relies on them.
<!-- review:end -->
