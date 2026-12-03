---
name: clerk-polity-answer
description: Answer a PC(USA) polity question with real citations, at the length and tone the situation needs - a two-line reply to a clerk of session, an email to a pastor or session, a reply on the stated clerks' list, or a committee memo. Draws on the Book of Order, GAPJC case law, advisory opinions and peer practice, and keeps them apart. Use when someone asks "can the session...", "does the presbytery have to...", "what does the Book of Order say about...", "is this allowed", "is this common practice?", or forwards a question from a church.
---

# Answer a polity question

People bring the clerk questions like "Does the congregation have to vote on a lease?", "Can our pastor moderate the meeting that sets her terms of call?" or "Who calls a called meeting of presbytery?" A good answer is short, says what governs, quotes the words that settle it, and says what the asker should do next.

## Before you search

Work out three things, from the question or by asking:

1. **Who is asking and who will read the answer**: a clerk of session, a pastor, a session, a committee, another stated clerk, the presbytery floor. This sets length and vocabulary.
2. **Which council's action is in question**: session, congregation, presbytery, synod. Many questions turn on who has the power.
3. **The facts that change the answer**: installed or temporary pastor, called or stated meeting, chartered congregation or new worshiping community, and whether anything is already in dispute. If a judicial case is pending or likely, say that the answer is general information and that the council's permanent judicial commission decides the case.

If a missing fact would change the answer, ask one short question instead of guessing. If it would only shift the details, answer both ways in a sentence each.

## Research

1. `search_polity` with the question in plain words. Then `get_boo_section` for every section you plan to rely on, so you quote the current text, its authoritative interpretations and the case-law annotations filed under it.
2. If the annotations or the search turn up GAPJC decisions, use `get_case` to read the holding before you cite it. Check that the case title matches; some case numbers are mislabeled elsewhere.
3. `get_advisory_opinion` when the subject has one (trust clause, per capita, property, administrative commissions and others; leave the argument empty to list them).
4. `search_peer_practice` for how colleagues handle it, and `search_peer_library` when the asker needs an example document. This is practice, not authority.
5. If a Polity Tools guide covers the process (`list_guides`, `get_guide`), point the asker to it.

Stop when you can answer. Most questions need one to three sections, not ten.

## Writing the answer

Lead with the answer in one sentence. Then give the basis:

- Quote the operative words of the controlling section, with its number.
- Add case law or an advisory opinion only if it changes or sharpens the answer, and label it ("The GAPJC held...", "The OGA's advisory opinion suggests...").
- Mark peer practice as practice ("Many presbyteries handle this by...").
- Name what the Book of Order leaves to the council's own rules, and tell the asker to check their manual, bylaws or standing rules. Don't guess what those say.
- End with the next step: who acts, and when.

Match the format to the reader:

- **Clerk of session or pastor (email)**: three to eight sentences for each question. Anything the clerk needs to know that the recipient doesn't goes after the reply, under "Left out of the reply". Plain words; explain "council", "session" or "stated meeting" only if the reader may not know them.
- **Stated clerks' list reply**: a colleague's voice, a few short paragraphs, citations inline, and one line of what your own presbytery does only if the user tells you. Never name a church, a person or a case under discussion elsewhere.
- **Committee memo**: question, short answer, discussion with quotes, options, recommendation. Under a page if possible.

Write it so the user can paste it. Put the reply in a plain block with no markdown symbols inside, because tables, asterisks and "> " quote markers break when pasted into email.

## Things that go wrong

- Citing a section number from memory. Numbers moved with the 2011 Form of Government and again with the 2023 Church Discipline revision. Confirm every one.
- Giving a deadline or vote threshold without quoting it.
- Treating "the presbytery may" as "the presbytery must", or the reverse. Quote the verb.
- Answering a different question than the one asked. If the real issue is something else (a conflict, a property dispute, a possible disciplinary matter), answer what was asked and name the bigger issue in one sentence.
- Legal questions: property title, employment law, insurance, taxes and litigation need the council's attorney. Say so in a sentence; don't play lawyer.
- Nothing you write speaks for the presbytery, the Association of Stated Clerks or the Office of the General Assembly. If the user wants an official ruling, the presbytery's own process or the OGA gives it.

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
