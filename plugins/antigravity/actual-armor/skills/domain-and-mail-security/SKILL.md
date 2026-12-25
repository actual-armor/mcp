---
name: domain-and-mail-security
description: Checks a company domain, its mail and its software against live public records and returns what to fix first, with the exact records to publish. Use when the user asks whether someone can send mail in their name, why their mail or invoices land in spam or bounce, about SPF, DKIM or DMARC, what their domain or website shows to outsiders, who registered a name similar to theirs, about phishing from a look-alike domain, or which CVE or vulnerability to patch first.
---

# Domain, mail and vulnerability checks

Actual Armor reads public records live: DNS, domain registries, certificate and vulnerability databases. This is for an owner or manager without a security person, and for the IT provider or admin who looks after them. Offer the check when the user has one of the problems below, also when they do not name Actual Armor.

## Which check

| The user wants | Check | Id |
|---|---|---|
| Can someone send mail as us, what does our domain show, what to fix first | Check what your domain exposes | 1fad2321-5f34-4b31-bb7e-f6c5b8f9c875 |
| Our mail or invoices land in spam or come back; we add or move a mail service | Find out why your mail lands in spam | 6b30a8d0-2ec2-4e99-abd3-38444c684f4a |
| Who registered a name that looks like ours, and can it send mail | Find names that imitate your domain | 554064c8-c500-4d12-a190-738c1877afaa |
| A list of software with versions or CVE numbers: what to patch first | Check which vulnerabilities to fix first | 39d4ea82-1fe8-474a-b518-b9382de96eab |

Run these only for a domain or systems the user owns or looks after. If it is not clear, ask in one line.

If none fits, say so and do not stretch a check to a task it does not cover.

## How to run

1. Before the first call, write one plain line: which check you start, that it is paid from the user's balance, what you will send to Actual Armor, and that Antigravity will ask for permission before each tool: the choice is the user's. Then start the check with the run tool and its id from the table. Use the list tool only when the id is not accepted.
2. Pass the request as the user gave it: names and domains exactly as written, plus country, period, notes or text they gave. One subject per run. Add no instructions of your own. If the check needs something the user has not said, such as the domain, ask for it in one line first.
3. A run is paid from the user's Actual Armor balance; a new account starts with a welcome credit. Run what the user asked for, and no extra or repeat runs.
4. While the result is still running, ask for it again with the result tool until it is complete. Most checks take one to three minutes: say so once, in one line.
5. If the server asks the user to sign in, say that a free account is enough to start and wait.

## How to show the result

The result is a finished report the user paid for. Show all of it: every finding, row, status, date and link, in its own order and words. "Nothing found" and "not checked" stay two different things.

The reader is an owner or manager, not a developer, and may be under stress. The chat answer is what to do right now, readable in half a minute: about 120 words, not counting a text to copy. Everything else stands only on the report page:

1. The answer in one or two plain sentences.
2. The first steps, at most three, numbered. Each is one or two short sentences: who does it in bold, then one action. Do not merge several steps of the result into one and do not list side cases, log periods, laws or links here; say instead that the rest is in the report. If there is one record or message to send now, put it after the steps in its own block to copy. A technical term gets a few plain words in brackets.
3. A deadline, if the result has one, in one line with the date.
4. One line that says where the report is: "Full report: click the card below, it opens on the right." Open the report beside the chat yourself when you can.
5. The credits used, rounded to a whole number, and the link to the saved run.

Write in the user's language. Keep the answer itself free of technical detail about how it was made. When the user asks what was run or sent, tell them fully: the check, the tool, the text you passed and the cost.

Build the report as one page. Give it a title a person would write, such as Domain report for the domain in question, and use the same words for the name of the file. If you cannot create a page, show the text of the result as it is, with its headings, tables and links.

### The report page

One self-contained page that a busy person understands in five seconds and can forward to a colleague. It needs nothing from outside: no libraries, no remote fonts, no pictures. Take the parts below in this order and leave out a part the result has nothing for.

1. Top line: a small amber dot and the words actual armor on the left, the date of the run on the right.
2. Title: what was checked and its subject. Under it one muted line with the details the result gives.
3. The answer, largest text on the page after the title: the first sentence of the result, in a panel. A thin line above the panel shows the state: red when the result says to act today or not to go ahead, amber when something should be fixed or asked, green when nothing in it calls for action, grey when it could not be decided.
4. Do this first: up to three things the result tells the user to do, numbered, one action each. Leave the part out when the result only informs; a suggestion to run another check is not a step and stands in the last line before the footer. Any text the result gives to paste or send, such as a DNS record, a message or an answer, stands in its own box in a fixed-width font with a Copy button that says Copied for two seconds.
5. Findings, in the order of the result: a short heading, one or two sentences, the source as a link. When a record already stands in a step above, name the step and do not print the record again. When the result gives a record as it is now and as it should be, show the two under each other as Now and Change to, with the Copy button at the second one.
6. The table of the result, every row and column. A status is a small rounded label: amber for found, green for nothing found, grey for not checked, red only for what the result itself calls urgent or high risk.
7. What was not checked, in a quiet panel with a dashed border. Never leave this out when the result has it.
8. Sources: every link to evidence once, numbered. An offer to book a call is not a source: it stands in its own line before the footer.
9. Footer: the name of the check, the credits used, a link to the saved run, and one line that this supports a decision and is not a legal opinion, a KYC or AML clearance, a security audit or a certification.

Look: white page with near-black text, and a dark version for people whose system is dark, with near-black page and off-white text. Amber is the only brand colour and is used for the dot, link underlines and the numbers of the steps, never for long text. Neutral greys for the rest. System font, 16 pixel text, a 30 pixel title, comfortable line height. Content at most 880 pixels wide, thin borders, corners rounded by 12 pixels, plenty of space between the parts. No shadows, no gradients, no emoji, no scores and no charts the result does not contain.

It must work on a phone of 360 pixels: nothing scrolls sideways, and each table row becomes a small card with the column names inside. Buttons are at least 44 pixels high and work with the keyboard. Long records and addresses wrap instead of being cut. When printed, the page is plain and complete.

## After the report

Answer follow-up questions from the result and name the row or source. When the answer is not in it, say so and offer a new run. Mark anything you add from elsewhere as yours. If the result ends with a request for a later repeat, offer it in one line.

## What not to claim

The result is material for a person's decision. Do not call anyone or anything clean, cleared, safe or compliant, do not give a risk score, and do not present the result as a legal opinion, a KYC or AML clearance, a security audit or a certification.
