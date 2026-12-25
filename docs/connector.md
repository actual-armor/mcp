# Actual Armor connector guide

The connector lets you run Actual Armor checks from inside Claude and other clients
that support the Model Context Protocol (MCP).

Server address: `https://chat.actualarmor.com/v1/mcp`

**Who writes the answer.** The result of a check is written by Actual Armor's own AI
agents, not by the assistant you ask. Your assistant passes your request to Actual
Armor and shows you what comes back. The agents run on Actual Armor's infrastructure,
operated by Tuluko Group OÜ, and use large language models from OpenAI, Google,
Anthropic and xAI, chosen per check.

## 1. What the connector does

Fourteen checks are available through the connector.

**Security**

- **Check what your domain exposes.** What your company's domain shows to outsiders
  and what to fix first, from public records only. Give a domain you own or are
  authorised to review.
- **Find names that imitate your domain.** Which of 36 similar names others hold, which
  can send mail and what to do today. Give a domain you own or look after.
- **Find out why your mail lands in spam.** The cause and the exact records to change.
  Give the domain you send from and, if you have it, the bounce message.
- **Check which vulnerabilities to fix first.** A fix order: what is already exploited,
  whether it fits your version and which update closes it. Give your software with
  versions or a list of CVE numbers.
- **Draft answers to a security questionnaire.** A first-draft answer to every
  question in a customer's security questionnaire, with honest gaps and what closes
  each. Paste the questionnaire and a few facts about how your company works.
- **Get a first-hour plan for a security incident.** An ordered first-hour plan from
  your country's official guidance. Describe what happened and your country.
- **Build an incident timeline from your notes.** One dated timeline, with a source,
  status and confidence for every event and the conflicts and gaps shown.

**Companies**

- **Check a company before you sign.** A short linked note on what the company's
  register, courts, news and reviews show, which signals to follow up and what to ask
  before you sign.
- **See what changed at a company.** A dated list of what changed in the last year:
  management, ownership, legal status, filings, lawsuits, with links and what to
  re-check.
- **See what people said about your business this week.** Reviews, posts, news and
  forum threads grouped into themes with quotes, plus the items that need your reply.

**Research and media**

- **Research a question from public sources.** Each part of one research question
  answered with its strongest public source, a confidence level, a timeline and what
  is still unknown.
- **See how a topic is framed in the media.** The main angles news and social posts
  use for a topic this week, with an example and link for each and whether it is
  gaining or fading.
- **Check a video or post for signs of editing.** Where a viral item came from, what
  fact-checkers said, each sign of editing or missing context with an innocent
  explanation, and what to check next.
- **Check claims against public evidence.** Each claim rated against public sources,
  with the evidence for and against, the figures the sources actually give and what
  stayed unresolved.

Each result is also saved in your Actual Armor history, where you can open it again
or share it.

## 2. How to connect

1. In Claude, open the connectors settings and add a custom connector with the server
   address above.
2. Claude opens the Actual Armor sign-in page. Sign in with Google. If you do not have
   an account yet, one is created at this step.
3. Review the consent screen and allow access. Claude can then find and run the checks
   listed above on your behalf. It cannot see your balance history, change your
   account or reach anything else.

You can see every connected application and revoke its access at any time in your
Actual Armor profile, under connected applications. Revoking takes effect
immediately.

## 3. How to use it

Ask in your own words. For example:

- "Draft answers to this security questionnaire from a customer: [paste]. We are a
  20-person SaaS company on AWS."
- "Check Northvolt AB in Sweden before we sign a supply contract."
- "How is the EU AI Act being framed in the media this week?"

The more precisely you name the subject, the better the result: for a company add the
country and, if you have it, the registration number or website; for a topic add the
period. Without an identifier the check still runs and tells you where a namesake
could not be told apart.

A check usually takes one to three minutes. The assistant waits for it and returns the
result.

## 4. Tools

The connector exposes three tools to the assistant:

- `list_solutions` — finds the checks available to your account, by name or by what
  you want to do. Read-only.
- `run_solution` — runs one check with your request. This is the only tool that uses
  your balance, and your assistant asks you before calling it unless you have allowed
  it to run without asking.
- `get_solution_run` — returns the status and the result of a check that is still
  running or has finished. Read-only.

The assistant sees only the name and the short description of each check. The
instructions a check runs on are never sent to it.

## 5. Accounts and billing

- You need an Actual Armor account. Signing in on the consent screen is enough to
  create one. A new account starts with a welcome credit that you can spend on your
  first checks.
- Each check is paid from the prepaid balance of that account, on the same terms as in
  the Actual Armor application. The result says how many credits the check used.
- When the balance is not enough, the check does not start and the assistant gets a
  message with a link to the top-up page.
- Nothing is charged through Claude or by Anthropic. Billing is between you and Tuluko
  Group OÜ under the [Terms of Service](https://actualarmor.com/terms-of-service/).
- Up to three checks can run at the same time on one account; request rates are
  limited to protect the service.

## 6. What is sent and stored

- **What we receive.** Only what the assistant passes in a tool call: the check to run
  and your request to it — the company, domain, topic or text you gave, the period
  and any identifier. We do not receive the rest of your conversation, your files or
  the assistant's memory.
- **What we store.** The request and the result are saved as a chat in your Actual
  Armor history, marked as started through the connector, together with the record of
  what ran and how many credits it used.
- **How to delete it.** Delete the chat in your Actual Armor account. Retention of
  account and billing records is described in the
  [Privacy Policy](https://actualarmor.com/privacy-policy/).
- **What the checks read.** The material you pass in the request, and public sources:
  public registries and court records, official guidance, news, reviews, social posts
  and other openly published pages. The domain check works from public records only.

What you may and may not use the checks for is set out in the
[Acceptable Use Policy](https://actualarmor.com/acceptable-use-policy/).

## 7. What the results are not

- Material for a person's decision — not legal advice, a security audit, a
  certification, a KYC/AML clearance, a risk score or a finding of fact. A drafted
  questionnaire answer is a draft for you to check, and a sign of editing is not proof
  of manipulation.
- "Nothing found" covers only what was actually checked; each result names what was
  not checked.
- Commercial databases such as World-Check, Dow Jones or LexisNexis are not used and
  are never claimed.
- A check is a single run, not ongoing monitoring. Results are produced with AI models
  and can be wrong; verify what matters against the cited source.

## 8. Troubleshooting

- **The sign-in page does not open or the connection fails.** Remove the connector in
  Claude and add it again; make sure pop-ups are allowed for the sign-in page.
- **"Not enough balance".** Open the link in the message, top up, and ask the
  assistant to run the check again.
- **The assistant says no suitable check was found.** Ask it to list the available
  Actual Armor checks, then name the one you need.
- **The result did not arrive.** Ask the assistant to get the result of the last run.
  It is also in your Actual Armor history.
- **You want to stop access.** Revoke the application in your Actual Armor
  profile, or remove the connector in Claude.

## 9. Support and operator

Questions and problems: chat@actualarmor.com. Actual Armor is operated by
Tuluko Group OÜ, registry code 14335661, Tuukri tn 19-315, 10120 Tallinn, Estonia.
