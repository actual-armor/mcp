# Actual Armor plugin for Claude Code

Connects Claude Code to the Actual Armor server and adds a skill that tells Claude
when to use the checks and how to show their results. Nothing runs on your computer.

**Who writes the answer.** The result of a check is written by Actual Armor's own AI
agents, not by the assistant you ask. Your assistant passes your request to Actual
Armor and shows you what comes back. The agents run on Actual Armor's infrastructure,
operated by Tuluko Group OÜ, and use large language models from OpenAI, Google,
Anthropic and xAI, chosen per check.

## Sign in

After the plugin is added, open the list of connected servers in Claude Code, choose
Actual Armor and sign in in the browser. A new account starts with a welcome credit.

## What is included

- Actual Armor server with three tools: list the checks, run a check, get the result
  of a run.
- Skill that picks the right check and shows its result as a designed report with every finding, source and date.

## Checks

- Security: what your domain exposes, first-draft answers to a security
  questionnaire, a first-hour plan for an incident, an incident timeline from your
  notes.
- Companies: a check before you sign, what changed at a company, what people said
  about your business this week.
- Research and media: a research question from public sources, how a topic is framed
  in the media, signs of editing in a video or post, claims against public evidence.

## Data and billing

The plugin sends only what Claude writes in a tool call: the check to run and the
request to it. Each run is paid from your prepaid Actual Armor balance.
