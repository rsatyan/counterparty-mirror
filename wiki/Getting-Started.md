# Getting Started

## Installation

The Counterparty Mirror is a Claude Skill. It runs inside Claude (claude.ai, Claude Code, or any Claude-powered client that supports skills).

### Option 1 — Claude Code

1. Clone or download this repo.
2. Copy the entire `counterparty-mirror/` folder into your Claude Code skills directory (typically `~/.claude/skills/` — check [Claude's skills documentation](https://docs.claude.com/en/docs/claude-code/skills) for your platform).
3. Restart Claude Code if it's running.
4. In a new Claude conversation, paste an email draft and ask Claude to preview how it'll land. The skill will auto-trigger.

### Option 2 — Claude Web / Desktop

Skills infrastructure varies across Claude surfaces. Check the [Anthropic documentation](https://docs.claude.com) for the current upload and activation flow for your product.

### Option 3 — Run it as a prompt (no skill install)

If you can't install skills in your environment, you can still use the Counterparty Mirror by pasting the contents of `SKILL.md` into the first message of a new Claude conversation as a system-style prompt, followed by your draft. It's less seamless, but fully functional.

## Your first invocation

In any new Claude conversation, paste something like this:

> *"Preview this email before I send it. Going to my CFO — she's pushed back on my last two proposals for being 'light on payback math.' No prior thread. Draft below.*
>
> *Subject: ML Platform Proposal — $400K*
>
> *Hi Marta, I wanted to walk you through our proposed investment..."*

Claude will:

1. Recognize the trigger ("preview this email") and load the skill
2. Parse your draft and context
3. Ask for any missing inputs (prior thread, mode preference) if needed
4. Return output in the default Reaction mode, and offer Volley or Red Team as alternatives

## The inputs the skill asks for

In order of value:

1. **The draft itself** — paste the full subject line and body.
2. **The recipient** — name + role + 3-sentence relationship context (Tier 1), OR role + company + optional LinkedIn (Tier 2), OR just role/title (Tier 3 archetype fallback).
3. **Prior thread** — the last 2–3 messages the recipient sent in this thread. This is the single highest-signal input available. Paste it whenever you have it.
4. **Cultural context** — only if cross-border. Recipient's country, working language, org type.
5. **Stakes** — one sentence on what a good outcome looks like.
6. **Mode** — Reaction (default), Volley, or Red Team.

If you skip any of these, the skill will ask for them (or fall back to archetypes and name its uncertainty).

## Picking a mode

- **Reaction** (default) — *"How will this land?"* Best for the 80% case: a quick gut-check before sending.
- **Volley** — *"Show me the reply thread."* Best when you want to see if your email gets to the outcome you want, or when the recipient's probable reply will shape what you say next.
- **Rred Team** — *"What are all the ways this goes wrong?"* Best for high-stakes emails: disputes, resignations, negotiations, difficult family conversations. More comprehensive, less narrative.

## What the skill does NOT do

- It does not rewrite your email unless you explicitly ask. The default output is preview, not polish.
- It does not score your email 0–100. That's a different category of product (Lavender, Boomerang Respondable).
- It does not store emails. Each session is clean.
- It does not simulate minors under any framing.
- It does not help draft manipulation, gaslighting, or exploitation of vulnerability. See [[Refusals and Ethics]].

## Next steps

- Read [[The Three Modes]] to understand which mode to use when.
- Browse the [[Archetype Library]] if you want to see what Tier 3 fallback looks like.
- Try the [[Worked Examples]] — six test cases showing the skill across work, sales, and personal contexts.
