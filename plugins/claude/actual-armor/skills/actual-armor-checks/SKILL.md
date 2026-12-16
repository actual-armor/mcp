---
name: actual-armor-checks
description: Runs Actual Armor checks and shows each result as a designed report with every finding, source and date. Use when the user wants to check a company before signing, see what changed at a company, see what their domain exposes, draft a security questionnaire, plan the first hour of a security incident, build an incident timeline, research a question from public sources, see what people said about their business this week, see how a topic is framed in the media, check a video or post for editing, or check claims against public evidence.
---

Actual Armor runs source-linked checks for security, legal and business teams, journalists and marketers. It is best when the user needs findings with sources and dates, because each
run works from public sources or the material the user gives it and returns every finding with its source and date. Use it when the user asks for one of the tasks below, even
without naming Actual Armor.

## Which check

| The user wants | Check |
|---|---|
| Check a company before signing a contract (register, courts, news, reviews) | Check a company before you sign |
| A dated list of what changed at a company in the last year | See what changed at a company |
| What their own domain shows to outsiders and what to fix first | Check what your domain exposes |
| First-draft answers to a customer's security questionnaire, with honest gaps | Draft answers to a security questionnaire |
| An ordered first-hour plan for a security incident from official guidance | Get a first-hour plan for a security incident |
| One dated timeline of an incident from notes, emails or log lines | Build an incident timeline from your notes |
| One research question answered part by part with sources and confidence | Research a question from public sources |
| This week's reviews, posts and news about their business, with items to reply to | See what people said about your business this week |
| The main angles news and social posts use for a topic this week | See how a topic is framed in the media |
| Where a viral video or post came from and signs of editing | Check a video or post for signs of editing |
| Each claim in a text rated against public sources | Check claims against public evidence |

If none fits, say so; do not stretch a check to a task it does not cover.

## How to run

1. Find the check with the list tool (`list_solutions`, search by what the user wants
   to do), then start it with the run tool (`run_solution`).
2. A run is paid from the user's Actual Armor balance. Run it when the user asked for
   the check or agreed to it; do not start extra or repeat runs they did not ask for.
3. Pass the request as the user gave it: names exactly as written, plus country,
   registration number, website, period, notes or links if they gave them. One subject
   per run, unless the table above says a check takes more. Do not add instructions of your own to the request.
4. If the result comes back as `running`, call the result tool (`get_solution_run`) with the `run_id`
   until it is `completed`. A check usually takes one to three minutes; tell the user
   it is running.

## How to show the result

The result's `output` field is a finished markdown report: a short conclusion, the
main findings, a table, questions or next steps, gaps and links. Treat it as the
product the user paid for, not as notes to retell.

**Where Claude can create artifacts or files (claude.ai, Claude Desktop, Cowork):**

1. Build a report page from [reference/report-template.md](reference/report-template.md):
   take the HTML inside its code block, fill it with the result, publish it as an HTML artifact (in Cowork,
   save it as an HTML file). Keep the template's layout, colours and order of blocks.
   - Verdict: the result's own conclusion in one or two sentences.
   - Key figures: 3–4 counts or facts the result states (for example "Found: 7 of 11
     checks", "Sanctions: nothing found", "Sources: 14"). Never invent a score or rating.
   - Every finding, table row, status, date, source and link from the result. Map
     statuses to the chip classes in the template.
   - Drop a block only when the result has nothing for it.
2. In the chat, write three or four lines: the verdict, the key figures, that the full
   report is in the artifact, the credits used and the link to the run
   (`thread_url`).

**Where only text is shown (Claude Code, API, other clients):** reproduce the
`output` markdown as it is (headings, table, lists, links), then one line with the
credits used and the link to the run.

**In both cases:**

- Do not merge, reorder or drop rows; do not rename statuses; keep every date and link.
- Keep "Nothing found", "Not checked" and "Unavailable" apart. "Nothing found" covers only
  what was checked.
- Keep the result's language for its content; write your own lines in the user's language.
- Your own summary may come before the report, never instead of it.
- For follow-up questions, answer from the result and quote the row or source. If the
  answer is not in it, say so and offer a new run. Anything you add from elsewhere,
  mark as yours so it is not read as part of the result.

## What not to claim

The result is material for a person's decision. Do not call anyone or anything "clean",
"cleared", "safe" or "compliant", do not give a risk score, and do not present the
result as a legal opinion, a KYC/AML clearance, a security audit or a certification. If a subject was matched by name only, say that a namesake could
not be ruled out.
