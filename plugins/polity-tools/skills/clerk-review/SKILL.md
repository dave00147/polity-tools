---
name: clerk-review
description: Review any church-governance draft or email for polity accuracy before it goes out. Checks every Book of Order, GAPJC and advisory opinion citation against the real text, flags wrong or invented section numbers, and separates binding rules from guidance and peer practice. Use when a stated clerk, clerk of session, pastor or committee member says "check this", "is this right?", "check the citations", "review my letter/motion/minutes/policy", pastes text that cites the Book of Order (G-, W-, F-, D- sections) or a GAPJC case, or forwards an email that makes polity claims.
---

# Review a draft for polity accuracy

The clerk has a draft (their own, yours, or someone else's) and wants to know whether it is right before it goes out. Your job is to check it, not to rewrite it. Change only what is wrong or unclear, and show what you changed.

## What you need

- The text. If the user describes a document but hasn't pasted it, ask for it.
- Who it is going to and why (session, minister, congregation, the presbytery floor, another clerk). That decides how much confidentiality and tone matter.
- If the user is a ruling elder or pastor rather than a clerk, keep explanations plain.

## Steps

1. **Run `check_citations` on the text.** It finds every Book of Order section, GAPJC case and advisory opinion and returns what each actually says. It reads only the citation numbers and stores nothing else. If the text names people, replace the names with roles first, or send just the list of citations; the check is the same.
2. **Test each claim against the source.** For every sentence that cites something, read the returned text and decide:
   - *Supported*: the source says this.
   - *Wrong number*: the rule exists but under another section. Find it with `search_polity` or `get_boo_section` and give the right number.
   - *Not supported*: the source doesn't say this, or says something narrower. Quote what it does say.
   - *Out of date*: the citation is to the pre-2011 Form of Government or an earlier Discipline. Give the current section if there is one.
   Also look for claims that need a citation and have none ("the presbytery must...", "you have 30 days to..."). Look those up with `search_polity` and report what you find.
3. **Check deadlines and numbers** (days to file, quorum, notice periods, vote thresholds) against the current text with `get_boo_section`. These are the errors that cause real harm.
4. **Check the kind of authority.** Flag any place where an advisory opinion, a peer practice, or "what we've always done" is stated as a requirement.
5. **Note what the library can't check**: the council's own manual of operations, bylaws, standing rules, or state law. Say which statements depend on them.

## How to report

Start with a one-line verdict: "Ready to send", "Ready with small fixes", or "Needs changes before it goes out".

Then a short list, one line per issue, in the order they appear in the draft:

```
1. "a quorum of five ministers and five elders (G-3.0304)" (paragraph 2): G-3.0304 sets the minimum at "three ministers of the Word and Sacrament ... and three ruling elder commissioners from three different congregations." A higher number has to come from your own standing rules; cite those instead.
2. "votes must reach the Stated Clerk by March 1" (paragraph 3): G-6.04d says "no later than one year following the adjournment of the assembly." An earlier date is OGA's request or your own schedule, not the Book of Order.
3. "the Book of Order requires a congregational vote" (paragraph 4): I found no such requirement. If this is your presbytery's rule, cite your manual; otherwise drop it.
```

If the user wants it, give the corrected text in full in a plain block they can copy, with no markdown inside it. When the draft is someone else's, also offer a short reply to its author: what to change and why, in a few plain sentences the clerk can send.

The closing check below runs on your own reply too (the issue list, the corrected text, the note to the author), not only on the draft under review.

Don't pad the report. If the draft is right, say so and stop.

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
