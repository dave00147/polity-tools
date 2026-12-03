# Polity Tools for Claude

A plugin for PC(USA) stated clerks. It adds the Polity Tools library (a connector) and thirteen skills to Claude.

## What it does

Polity and writing (works in any Claude chat):

- **clerk-polity-answer**: answer a polity question with the Book of Order text, case law and advisory opinions quoted
- **clerk-review**: check a draft or email for polity accuracy and wrong citations before it goes out
- **clerk-meeting-prep**: docket, consent agenda, moderator's script, welcome letter, clerk's report
- **clerk-minutes-review**: check draft minutes; the annual review of session records
- **clerk-letter-of-standing**: letters of standing and requests for them
- **clerk-judicial-process**: the clerk's part in church discipline, with deadlines
- **clerk-policy-from-peers**: draft a policy from other presbyteries' current examples
- **clerk-ga-season**: amendment summaries, the vote, overtures and commissioners

The roll and the national record:

- **clerk-roll-from-minutes**: read presbytery, COM and commission minutes and list every roll change with its date and action number
- **clerk-fine-line**: proof the Fine Line and the year-end Minister and Church Summaries against the presbytery's records, and build a corrections list
- **clerk-eminister**: file minister and CRE changes in eMinister, one approved change at a time; look up ordination dates and call history
- **clerk-portal**: the Stated Clerk Portal (officer changes on the Mid Council Change Form, church change forms, notifications, reports, statistics, ID cards, exam readers) and CLC searches
- **clerk-portal-checkup**: a read-only sweep of what OGA has against what the presbytery has done (officers never reported, transfers waiting, deaths not filed, forms never processed, calls with no CLC record, stale contacts) with a short list of what needs attention

The last three drive the browser, so they need **Claude in Chrome** (the side panel, on a paid Claude plan) with you signed in to the portal yourself. Claude never types your password, and it asks before every submission. Without Chrome, it gives you the steps to do by hand.

## Setting up

1. Install the plugin: in Claude, **Customize > Plugins**, then add this marketplace or upload the plugin file you were given, and install **polity-tools**.
2. Connect the library: open the plugin's **Connectors** tab and connect **polity-tools**. Sign in with the email address the Association of Stated Clerks has for you; a 6-digit code arrives by email. The library is for PC(USA) stated clerks and the people who work with them. If no code arrives (check spam first), your address isn't on the list yet: ask on the Association's Google Group to be added.
3. For eMinister and the portal: install Claude in Chrome, sign in to the Stated Clerk Portal in Chrome, and open the Claude side panel there.

## What to know

- The library answers come from the Book of Order and other published sources, the Polity Tools guides, and de-identified material from colleagues. It's help from colleagues, not legal advice, and it doesn't speak for the Association of Stated Clerks or OGA.
- What Claude searches for in the library is logged under your sign-in, with the time and your network address, so the service can be kept useful. Drafts sent for a citation check are read for their citation numbers and not stored. The skills tell Claude not to put people's names or record details into library searches.
- Records skills show you every change before it's submitted. Deaths, removals and dismissals each need their own yes.
- Something wrong or missing? Ask Claude to "report a problem to Polity Tools".
