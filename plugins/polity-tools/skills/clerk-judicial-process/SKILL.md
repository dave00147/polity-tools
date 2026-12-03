---
name: clerk-judicial-process
description: Help a stated clerk or clerk of session handle their part of church discipline under the current (2023) Church Discipline, D-1 to D-10 - working out which process applies (remedial complaint, disciplinary allegation, appeal, request for vindication), what happens next and by when, whether a filing meets the requirements, the notices the clerk must send, and what can and can't be shared. Use it whenever someone mentions an allegation, accusation, complaint against a council, investigating committee, charges, trial, permanent judicial commission (PJC), appeal, censure, administrative leave, "who gets notified", "how long do we have", or a judicial case number - even if they only ask a narrow question.
---

# Judicial process: the clerk's part

In church discipline the stated clerk (or clerk of session) is a channel, not a decision-maker: they receive filings, report them to the right body, send notices, keep the record and the time limits, and protect confidentiality. Most harm in these cases comes from a missed deadline, a notice sent to the wrong person, or a confidential fact said in the wrong room. This skill exists to prevent those.

## Confidentiality first

Before you write anything, assume the matter is confidential. D-7.1103 says the investigation "is presumed to be confidential. Information is shared only on a need to know basis". Quote the current text with `get_boo_section` when it matters.

- Don't put names of the accused, the accuser or people alleged to have been harmed into anything beyond what its recipient is entitled to see. Use roles ("the accused", "the complainant") in general drafts.
- Ask the user before including any identifying detail in a letter, report or email.
- Reports to a council about a pending matter usually say that a matter was received and referred, without the substance. Check the exact requirement for the step at hand.
- If the user starts sharing case details you don't need, you can do the job with less; say so kindly.

## Work out where the case is

Ask, or determine from what the user says:

1. **Which kind of process**:
   - *Remedial*: a complaint that a council or entity did something wrong or failed to act (D-4 to D-6).
   - *Disciplinary*: an allegation that a person committed an offense (D-7 to D-10).
   - A request for vindication by someone who believes they've been wrongly accused (D-7.0202).
   - An appeal of a decision already made (D-6 remedial; D-10 disciplinary).
2. **Which council has jurisdiction** (session for church members; presbytery for ministers of the Word and Sacrament; the next higher council for a complaint against a council). D-7.03 and D-4.0206 cover this; read them.
3. **What has already happened, with dates**: when the filing was received, by whom, what has been sent.

Then read the matching chapter of the Polity Tools judicial guide: `get_judicial_guide` with no chapter lists them (remedial process, disciplinary process, appeal process, the permanent judicial commission, the local church and vindication, glossary, flowcharts). Use the flowcharts chapter to show where the case sits.

## Deadlines

Never state a time limit from memory. For each one that applies, look it up with `get_boo_section` and quote it. Examples of where they live: D-4.0205 (time limits for a remedial complaint), D-7.1501 (time limits for filing charges), and the "Filing an Appeal" sections in D-6 and D-10. Then lay out a dated timeline from the dates the user gave you:

```
Received [date] -> [next step] due by [date] (D-x.xxxx: "[quoted words]")
```

If a date is unknown, show the rule and leave the date blank. If a deadline may already have passed, say so plainly and point to what the text says about that (some limits can't be extended; others can).

## Notices and documents

The library has templates for the clerk's documents. Find the right one with `list_guides` (category "discipline-judicial") and `get_guide`. They include:

- `clerk-disciplinary-notices`: reporting receipt of an allegation, pretrial notice, citations of witnesses, delivering the decision
- `investigating-committee-documents`: notices, reports, charges, alternative resolution
- `letter-to-the-accused` and `letters-to-the-accuser`
- `remedial-process-notices`: transmittal, stays, citations, decision
- `pjc-orders-and-decisions`, `censure-and-restoration-notices`, `rights-of-the-parties-cards`

Use the template, fill in only facts the user gave you, and quote the section each notice rests on. Who must be notified, and of what, is spelled out in sections such as D-7.1102 (notification to participants); read the current text before deciding who receives what.

## Checking a filing

When the user asks whether a complaint, allegation, appeal or request meets the requirements, list each requirement from the current text (for example D-4.03 for the contents of a complaint), quote it, and mark each one met, not met, or can't tell from what was provided. Don't decide jurisdiction or standing yourself: say what the text requires and that the PJC (or the council, as the text says) decides.

## Limits of this help

- You assist the clerk; you don't advise a party. If the user is a party or counsel, give general information about the process and suggest they talk with their own counsel.
- Civil law (abuse reporting obligations, employment law, insurance, litigation) is outside the Book of Order. Allegations of abuse of a minor or vulnerable adult may also trigger mandatory civil reporting; say so and suggest the council's attorney.
- GAPJC decisions interpret these chapters; use `get_case` only for cases the annotations or the guide point to, and check the case title matches.

<!-- review:start -->
## Review before you hand it over

Do this every time, even for a short email. A clerk will sign or send what you wrote, and a wrong section number or an invented date in a council's letter does more harm than leaving the citation out.

1. **Check every citation with the library, not from memory.** Send the whole draft to `check_citations`. For each Book of Order section, GAPJC case and advisory opinion it reports:
   - If it doesn't exist, isn't current, or is flagged as mislabeled, fix it or take it out.
   - Read what the section actually says. If it doesn't support the sentence that cites it, change the sentence or the citation.
   - Where the draft depends on a rule, quote the operative words instead of paraphrasing them.
   `check_citations` can't see the council's own manual, bylaws or standing rules, Robert's Rules, or peer documents. Anything you relied on from those goes on the confirm list below.
2. **Keep the kinds of authority apart.** The Book of Order is binding. GAPJC decisions and General Assembly authoritative interpretations interpret it. OGA advisory opinions are guidance. Peer practice and other presbyteries' documents show what colleagues do, and are never requirements. Make sure the draft never presents peer practice or guidance as a rule.
3. **Look for facts you supplied yourself.** Names, dates, vote counts, deadlines, addresses, amounts and the council's own rules must come from the user or a document they gave you. If you inferred or assumed any, replace it with a blank such as `[date]` or put it on the confirm list.
4. **Check confidentiality** whenever the draft touches a judicial case, a minister's status, health, pay or personnel. Nothing should identify an accused person, a complainant or a case beyond what this recipient is entitled to know. When unsure, take it out and say so.
5. **End with a short "Before you send" note** under the draft, in this form:

   ```
   Before you send
   - Citations: [N] checked against the Book of Order. [All confirmed. / Fixed: G-x.xxxx was G-y.yyyy.]
   - Please confirm: [each fact, date, name or local rule a person must verify]
   - [Only if it applies: This touches property, employment or litigation; have the council's attorney look at it.]
   ```

   Keep it to what the clerk actually needs to check, usually three to six lines. If everything checked out, say so in one line.

If the Polity Tools tools aren't available in this conversation, say plainly at the top of the note that the citations are **unchecked** and must be verified against the Book of Order before anyone relies on them.
<!-- review:end -->
