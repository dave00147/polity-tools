---
name: clerk-letter-of-standing
description: Draft a letter of standing (certificate of good standing, letter of attestation) for a minister of the Word and Sacrament, or a letter asking another presbytery for one. Gathers the facts that must be right (ordination, date received, current ministry, no inquiry or charges pending) and leaves blanks rather than guessing. Use when a stated clerk mentions a letter of standing, certificate of good standing, attestation, a minister transferring to or from another presbytery, or a call that needs standing confirmed.
---

# Letters of standing

A letter of standing certifies a fact about a person, over the clerk's signature. Every date and status in it has to be one the clerk can stand behind, so this skill spends most of its effort getting the facts right and very little on wording.

## Which letter?

Ask, or work out from the request:

- **Certifying one of your own members** (they're transferring, in a call process, or someone asked): the letter of attestation, Template 1 in `get_guide("attestation-and-ac-motion")`.
- **Asking another council to certify someone who wants to join you**: `get_guide("letter-records-transfer")`.
- **A form someone else designed** (a chaplaincy endorser's form, another denomination's form): fill their form with the same facts, and use the letter only as a cover note if they want one.
- **Employment verification** (for example student-loan forgiveness forms) is not a letter of standing. The employer certifies employment, which is usually the congregation or agency, not the presbytery. Say so, and help only with what the presbytery can certify.

## Facts you need, and where they come from

| Fact | Where to get it |
|---|---|
| Full name as on the roll, and title | The presbytery's roll or directory (ask the clerk) |
| Ordination date and ordaining presbytery | The public PC(USA) Minister Directory. Use `lookup_minister` from Polity Tools, which reads it live and gives the ordination and every call with dates. Without Polity Tools, open https://ogaapps.pcusa.org/directories/#/minister and click the name, or ask the clerk to paste the entry. |
| Date and manner of joining this presbytery (transfer, ordination, reception from another denomination) | The presbytery's minutes or roll (ask the clerk) |
| Current position: installed or temporary pastor, validated ministry, member-at-large, honorably retired | The roll, or the directory's "(Current)" call |
| No inquiry initiated, no charges pending, no censure | **Only the clerk can certify this.** Ask directly: "Is any inquiry or charge pending, or any censure in force?" Never assume the answer. |
| Purpose and recipient | The request |

Where the directory and the presbytery's own records disagree, don't pick one. Show the clerk both and ask which is right; the national record may simply be out of date.

## Drafting

1. **Ask for their last letter.** Say: "Do you have a recent letter of standing on your letterhead, as a Word file? Attach it and I'll write this one into a copy of it." Most clerks keep one per minister, and it carries the letterhead, seal, signature image and the presbytery's own wording.
   - If they attach one, follow its layout and wording, changing only the facts.
   - If they don't have one, use the template text from `get_guide`.
2. Fill only facts you have. Leave anything missing as `[DATE RECEIVED]`-style blanks and list them.
3. Keep the two rules the template rests on, quoted from the current text with `get_boo_section`:
   - D-7.0502: a presbytery shall not grant transfer of membership to a minister "while an inquiry or charges are pending."
   - D-7.0302f: a minister transferred to another presbytery remains "subject to the jurisdiction of the first until received by the second."
4. If the answer to "anything pending?" is yes, stop, and don't draft the letter. If the clerk has already told you something is pending, come straight here. An investigating committee at work is an inquiry: D-7.0501 sends an allegation "to an investigating committee, which shall conduct an inquiry". A clean certificate can't be issued, and neither can one that leaves the paragraph out. D-7.0502 says the reasons "may be communicated by ... the stated clerk ... to the appropriate persons"; help the clerk decide with their presbytery's leadership what, if anything, to say. If they want to tell the other presbytery only that the letter is delayed, offer a two-sentence note that says nothing about the matter.
5. Date the letter, and keep the sentence that it speaks as of its date.

**Output.**
- If you can create files and the clerk gave you a Word letter, save the new letter as a copy of that file, with the letterhead and signature block untouched and a new file name (the minister's name and the date). Never edit their original.
- If you can create files but have no letter, make a .docx with the presbytery's name as a plain header and say where their letterhead should go.
- If you can't create files, give the body as plain text to paste onto letterhead.
- Never invent a letterhead, address, seal or signature line.

## Small things that matter

- Use "minister of the Word and Sacrament", the current Book of Order term.
- Honorably retired ministers are members in good standing; say "honorably retired" rather than leaving the position blank.
- Spell the receiving council's name exactly as it styles itself (many are "Presbytery of X", others "X Presbytery").
- After the presbytery acts on a transfer, the national roll has to be updated too. Remind the clerk if they haven't mentioned it.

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
