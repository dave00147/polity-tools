---
name: clerk-ga-season
description: The stated clerk's General Assembly work across the two-year cycle - neutral summaries of the proposed constitutional amendments for the presbytery's vote, the vote itself and reporting results to the Office of the General Assembly, overtures and concurrences, and electing and supporting GA commissioners. Use it whenever a clerk mentions amendments, "the amendments booklet", ratification, the presbytery voting on amendments, an overture, a concurrence, GA commissioners or advisory delegates, pc-biz, or "what did the General Assembly do".
---

# The General Assembly cycle

Every two years the General Assembly meets, acts on overtures, and sends proposed amendments to the presbyteries. The clerk's jobs around that are: help the presbytery understand and vote on the amendments, report the votes, handle overtures and concurrences, and elect and support commissioners. In all of it the clerk is neutral: the presbytery decides, and the clerk makes sure it decides with accurate information.

Use `ga_digest` for what the most recent Assembly did (leave the topic empty for the list; give an item number such as "CON-09" or a topic for details). It marks which items went to the presbyteries for a vote and links each to pc-biz. The official ballot text comes from the Office of the General Assembly's amendments publication; when the digest says the official text isn't available yet, tell the user to work from that publication once it's out.

## Amendment summaries for the presbytery

For each proposed amendment, one page or less:

```
Amendment [number/letter as OGA assigns it]: [short title]
What it does: [two or three plain sentences]
Current text -> proposed text: [the changed words only, with section number]
How it came: [overture from ___; GA committee; GA vote if known]
Advice the Assembly had: [Advisory Committee on the Constitution's advice, if any, and other advice, briefly]
Reasons given for: [one or two sentences, from the rationale]
Concerns raised: [one or two sentences, only if they're in the record]
If approved: takes effect [per G-6.04e, one year after the Assembly adjourned; confirm the date]
```

Rules for these summaries:

- Neutral. No recommendation unless the presbytery's own process (a committee, for example) asks for one, and then label it as that body's recommendation.
- Quote the changed text exactly from the official source. If you only have the digest's summary, say so.
- Look up the current text of each affected section with `get_boo_section`, so readers see what's changing.
- Book of Order amendments pass with a majority of all presbyteries (G-6.04e). Book of Confessions amendments follow a longer path and need two-thirds of the presbyteries (G-6.03d). Quote whichever applies.

## The vote and the report

- Ask how the presbytery votes on amendments (which meeting, debate time, ballot or voice, whether a committee presents). That's the presbytery's own rule; don't assume it.
- Draft the docket items and motions with the clerk-meeting-prep approach: one motion per amendment, voted separately.
- Record the votes as counts (yes / no) per amendment, the date, and the meeting, in the form the minutes need.
- Presbyteries report their votes to the Stated Clerk of the General Assembly through the Stated Clerk Portal. G-6.04d: votes go to the Stated Clerk "no later than one year following the adjournment of the assembly transmitting the proposed amendments." Confirm the current year's date in the portal, and remind the clerk to report soon after the vote rather than at the deadline.

## Overtures and concurrences

- G-3.0302d gives the presbytery the power to propose overtures to the General Assembly and to concur with other presbyteries' overtures. The requirement that an overture have at least one other presbytery's concurrence comes from a 2012 Assembly action noted under that section; the working procedure and deadlines are in the Manual of the General Assembly (`search_polity` with scope `ga_manual`). Proposals to amend the Book of Order must reach the Stated Clerk no later than 120 days before the Assembly convenes (G-6.04a). Quote these and work backward to a timeline with real meeting dates.
- For a concurrence, summarize the other presbytery's overture neutrally and draft the motion.
- `search_peer_library` can find other presbyteries' overtures and concurrences on the same subject.

## Commissioners

Start with `get_guide("ga-commissioner-kit")`: election, reporting the election, preparation, support during the Assembly, and after, with Word templates for the application, briefing, care plan, commissioning email and trip sheet. G-3.0302a makes electing commissioners the presbytery's responsibility; G-3.0501 says the Assembly has "equal numbers of ruling elders and ministers of the Word and Sacrament elected by the presbyteries". Check the current year's allotment and deadlines with the Office of the General Assembly; don't state them from memory.

## Things that go wrong

- Summaries that argue for or against.
- Working from the overture's original text when the Assembly amended it. Use what was actually sent to the presbyteries.
- Mixing up a General Assembly action (effective now) with a proposed amendment (effective only if the presbyteries approve).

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
