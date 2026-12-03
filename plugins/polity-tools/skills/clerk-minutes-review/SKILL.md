---
name: clerk-minutes-review
description: Review minutes and records - a draft of the presbytery's or session's own minutes checked against the docket, packet and what was actually decided, or the annual review of session records with a citation-keyed checklist, exceptions list and report to the presbytery. Use when a stated clerk or clerk of session mentions minutes, draft minutes, the record of a meeting, session records review, "minutes review", the synod's review of presbytery minutes, or asks whether minutes are complete or correctly recorded.
---

# Minutes and records review

Two different jobs share this skill. Work out which one the user means.

- **A. Checking a draft of your own council's minutes** before they're approved: are all actions recorded, correctly and completely?
- **B. The annual review of session records** that the presbytery carries out, or a higher council's review of the presbytery's minutes.

Both rest on G-3.0107 ("Each council shall keep a full and accurate record of its proceedings") and G-3.0108a, which asks the reviewing council to determine whether proceedings "have been correctly recorded, have been in accordance with this Constitution, have been prudent and equitable, and have been faithful to the mission of the whole church". Quote these from `get_boo_section` when you report.

## A. Checking a draft of the minutes

Ask for the draft and whatever shows what happened: the docket, the moderator's script, the packet, reports with their motions, and the clerk's notes or recording summary.

Check, item by item against the docket:

1. **Every motion is recorded with its exact text and its outcome** (adopted, defeated, referred, postponed, amended and then adopted). Motions from the packet that don't appear in the minutes are the most common gap.
2. **Required facts are there**: date, place, format, who moderated and clerked, that it opened and closed with prayer, that a quorum was present, attendance or the roll as your rules require.
3. **Elections and examinations** name the person, the office or action, and the result. Ordination, reception, dismissal and retirement actions need the dates the national roll will need later.
4. **Dissents and protests** are recorded as filed (G-3.0105 has the rules; check the current text).
5. **Consent agenda**: the minutes list what it contained, and anything removed for separate action is recorded separately.
6. **Nothing extra**: minutes record what was done, not what was said. Flag paraphrased debate, opinions, or confidential matters (closed sessions, judicial matters, personnel) that shouldn't be in the public record.
7. **Names and numbers** match the source documents.

Report as a numbered list keyed to the minutes' item numbers or page, each with the fix. If the clerk wants it, give the corrected passages ready to paste.

## B. Annual review of session records

Start with `get_guide("annual-review-session-records")`. It walks through the whole review (packet, timeline, groupings, a checklist keyed to Book of Order sections, classifying the result, the report, closing the loop, attestation). For a checklist from a neighboring presbytery, `search_peer_library` with type "session records review checklist" (there are about 90).

When the user gives you one session's minutes to review:

1. Read them against the checklist. Typical items: meetings opened and closed with prayer; quorum; moderator and clerk named; congregational meetings called and recorded properly; officers elected and ordained or installed; membership rolls and the register of baptisms, marriages and deaths kept; per capita and required reports; required policies adopted and reviewed; actions on the Lord's Supper and baptism; financial review.
2. Record each finding as an exception with the section it rests on, quoted, and a short note the session can act on.
3. Classify the result in the guide's categories: approved without exception, approved with exceptions, or not reviewed / not submitted. An exception is an instruction to correct something going forward, not a censure. Draft the note back to the session in that spirit: these are volunteers, and the point is to help them keep good records.

For a batch of sessions, keep two outputs apart. The clerk's working list can have one line per session (church, category, exceptions, follow-up). The report to the presbytery usually gives only the categories; many presbyteries handle each session's exceptions privately with its clerk. Ask which practice the clerk follows.

## Things that go wrong

- Reviewing against a checklist that cites the pre-2011 Form of Government. Old checklists are everywhere; confirm each citation.
- Treating your presbytery's preferences as constitutional exceptions. Label them as recommendations.
- Putting personal or pastoral details from session minutes into the presbytery's report. The report names exceptions, not people's circumstances.

If the user wants Word files and you can create files, make .docx files. Otherwise give plain text ready to paste.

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
