# Actual Armor for AI agents

Run Actual Armor checks from inside Claude and other AI agents. You ask in plain
words; the agent finds the right check, runs it on your Actual Armor account and
returns the result with its sources and dates.

**Who writes the answer.** The result of a check is written by Actual Armor's own AI
agents, not by the assistant you ask. Your assistant passes your request to Actual
Armor and shows you what comes back. The agents run on Actual Armor's infrastructure,
operated by Tuluko Group OÜ, and use large language models from OpenAI, Google,
Anthropic and xAI, chosen per check.

## Security

| Check | What you get |
|---|---|
| **Check what your domain exposes** | What your company's domain shows to outsiders and what to fix first, from public records only. For a domain you own or are authorised to review. |
| **Draft answers to a security questionnaire** | A first-draft answer to every question in a customer's security questionnaire, with honest gaps and what closes each. |
| **Get a first-hour plan for a security incident** | An ordered first-hour plan from your country's official guidance. |
| **Build an incident timeline from your notes** | One dated timeline, with a source, status and confidence for every event and the conflicts and gaps shown. |

## Companies

| Check | What you get |
|---|---|
| **Check a company before you sign** | A short linked note on what the company's register, courts, news and reviews show, which signals to follow up and what to ask before you sign. |
| **See what changed at a company** | A dated list of what changed in the last year: management, ownership, legal status, filings, lawsuits, with links and what to re-check. |
| **See what people said about your business this week** | This week's reviews, posts, news and forum threads grouped into themes with quotes, plus the items that need your reply. |

## Research and media

| Check | What you get |
|---|---|
| **Research a question from public sources** | Each part of one research question answered with its strongest public source, a confidence level, a timeline and what is still unknown. |
| **See how a topic is framed in the media** | The main angles news and social posts use for a topic this week, with an example and link for each and whether it is gaining or fading. |
| **Check a video or post for signs of editing** | Where a viral item came from, what fact-checkers said, each sign of editing or missing context with an innocent explanation, and what to check next. |
| **Check claims against public evidence** | Each claim rated against public sources, with the evidence for and against, the figures the sources actually give and what stayed unresolved. |

## Connect

**Claude (web, desktop, mobile).** Settings → Connectors → Add custom connector, with
this address:

```
https://chat.actualarmor.com/v1/mcp
```

**Claude Code.**

```bash
claude plugin marketplace add actual-armor/mcp
```

```bash
claude plugin install actual-armor@actual-armor
```

Then run `/mcp`, select Actual Armor and sign in.

**Other agents.** Any client that supports remote MCP servers with OAuth can use the
same address. The ready-made plugin folder is in [`plugins/`](plugins/).

Signing in with Google on the consent screen creates an account if you do not have
one. A new account starts with a welcome credit for your first checks.

## Try it

- "Draft answers to this security questionnaire from a customer: [paste]. We are a 20-person SaaS company on AWS."
- "Check Northvolt AB in Sweden before we sign a supply contract."
- "How is the EU AI Act being framed in the media this week?"

## Documentation

- [Connector guide](docs/connector.md) — tools, accounts and billing, what is sent and
  stored, what the results are not, troubleshooting.
- [Terms of Service](https://actualarmor.com/terms-of-service/) ·
  [Privacy Policy](https://actualarmor.com/privacy-policy/) ·
  [Acceptable Use Policy](https://actualarmor.com/acceptable-use-policy/)

## Support and operator

Questions and problems: chat@actualarmor.com. Actual Armor is operated by Tuluko Group
OÜ, registry code 14335661, Tuukri tn 19-315, 10120 Tallinn, Estonia.
