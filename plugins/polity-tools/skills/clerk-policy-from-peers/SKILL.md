---
name: clerk-policy-from-peers
description: Draft or revise a presbytery or session policy from the best current examples other presbyteries publish, with a side-by-side comparison and the Book of Order requirements it has to meet - minimum terms of call, sabbatical, family leave, boundary training, child protection, former-pastor boundaries, interim contracts, manuals of operations, closure or dismissal policies and more. Use when a clerk or committee says "we need a policy on...", "how do other presbyteries handle...", "update our manual", "compare our policy to others", or "find me examples of...".
---

# Policy from peer examples

Committees write better policies when they can see how five or six good presbyteries solved the same problem. The Peer Library holds more than 5,000 documents other councils publish, each with a summary, year, whether it reflects current polity, and a link to the council's own copy. Your job is to find the strongest current examples, show how they differ, and draft a policy that fits this presbytery, built on what the Book of Order actually requires.

## Gather first

- What the policy is for, and what problem prompted it (a new requirement, a case that went badly, an outdated manual).
- The presbytery's synod, so you can show nearby examples first, and its size.
- The current policy, if there is one. Revising is different from starting fresh: keep what works.
- Who adopts it (presbytery, a commission, the session) and any house style.

## Research

1. **What's required.** `search_polity` for the subject, then `get_boo_section` on each section that requires or limits the policy. Some policies are required of every presbytery or session; `get_guide("presbytery-required-policies")` and `get_guide("model-policy-library")` list them. Separate the must-haves from the choices.
2. **Model text.** `list_guides` for a Polity Tools model or template on the subject (leave policies, staff personnel manual, child protection, sexual misconduct, antiracism, bylaws, standing rules, manual of operations). If one exists, it's a good starting skeleton.
3. **Peer examples.** `peer_library_overview` shows the document types and counts. Then `search_peer_library` with the type and `current_only: true`, first within the user's synod, then across the church. Prefer documents marked as a best example or rated high for usefulness, and recent ones. Use `get_peer_document` with a specific question ("how many weeks of leave, after how many years?") to pull the relevant passages.
4. **Practice notes.** `search_peer_practice` for what clerks say works or causes trouble in practice.

Five or six good examples are enough. Prefer variety over volume: a large presbytery, a small one, one from the user's synod, one marked a best example.

## Output

**1. Comparison** (for reading, so a table is fine here): one row per example, columns for the provisions that actually differ (for example eligibility, length, pay, approvals, reporting), plus the council, year and source link. Add a row for "Book of Order requires" where it applies.

**2. Recommendation**: a few sentences on which approach fits this presbytery and why, with the trade-offs the committee should decide.

**3. Draft policy**: in the presbytery's voice, with numbered sections, and with required provisions clearly tied to their section numbers. Mark the choices the committee must make in brackets, e.g. `[12 / 16] weeks`. Don't copy peer documents wholesale: they belong to those councils. Use them for structure and ideas, write fresh text, and cite a council when you borrow a distinctive provision ("adapted from the Presbytery of X's 2024 policy").

**4. Sources**: every peer document used, with council, title, year and link, so the committee can read the originals.

If the user wants Word files and you can create files, make a .docx of the draft. Otherwise give the draft as plain text ready to paste.

## Things that go wrong

- Peer documents written before 2011 use the old Form of Government's section numbers and offices. Check `current_only`, and confirm every citation you carry over.
- A peer's local rule presented as a Book of Order requirement. Label the source of every requirement.
- Employment, tax, insurance and state-law questions (leave law, classification, background checks) need the presbytery's attorney or the Board of Pensions. Say where.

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
