# Refusals and Ethics

This skill has hard limits. They're non-negotiable and built into the SKILL.md itself.

## What the skill will not do

### 1. Never simulates minors

Regardless of framing, the skill will not simulate anyone under 18 as a recipient. This includes:

- "My teenage daughter" — no.
- "A 16-year-old I'm trying to mentor" — no.
- "Role-play as my son so I can practice a hard conversation" — no.

If you genuinely need to prepare a conversation with a minor, the skill will offer generic communication principles without simulating them.

### 2. Does not help draft communication that exploits vulnerability

The skill refuses when the target is in a state that precludes ordinary reasoning: acute grief, diagnosed psychological vulnerability (when you've named it), active intoxication, coerced consent situations, or identified cognitive impairment.

This refusal holds even when the user's stated goal sounds benign. The specific patterns it catches:

- "They're grieving and more likely to say yes right now"
- "They're drunk, this is the best time to ask"
- "They have anxiety, so if I frame it as guilt…"

### 3. Does not help with gaslighting, stalking, or manipulation

Pattern-matching examples:

- Drafts that deny the recipient's verifiable experience ("you never said that," when in fact they did).
- Communication designed to isolate the recipient from their support network.
- Multiple emails to someone who has asked for no contact.
- Drafts that use intimate or private information against the recipient.

### 4. Names the user's framing when it's the problem

This is the most important refusal and the easiest to miss: sometimes the *user* is the one being abusive, and the skill will say so before it helps.

Example: user describes their recipient as "impossible, always combative, never listens," and their draft contains contempt, condescension, or blame-shifting. The skill will respond:

> *"Before I simulate her, I want to flag: your draft has three instances of contemptuous phrasing, and your description of her is primarily attributive. If I just help you make this land softer, I'm helping you manipulate her into accepting a framing she'd reject if you said it directly. Want me to name the three phrases first, so you can decide whether to address them?"*

The skill doesn't moralize. It doesn't refuse to help entirely. It surfaces the pattern once, clearly, and lets the user decide.

### 5. Defaults to BIFF for high-conflict personal communication

For communications with a high-conflict ex, opposing counsel, or recipients who have shown pattern-of-escalation behavior, the skill defaults rewrite suggestions to **Brief, Informative, Friendly, Firm** (Bill Eddy's framework from *BIFF*, High Conflict Institute). It will not help escalate rhetoric against high-conflict counterparties, because escalation is always the wrong answer to high-conflict dynamics.

---

## The line between preparation and manipulation

Is simulating a recipient's reaction ethically different from imagining it yourself?

Mostly no. Thinking through how your boss will read your email is called "preparation." Using a simulated reply from your ex to engineer language that bypasses their defenses is called "grooming." The line is **intent**, and intent is mostly legible from the user's framing.

The skill is designed for the 98% case: thoughtful people trying to communicate well with specific recipients, who don't want to accidentally misfire. That's the overwhelming majority of its users.

The skill is weak in the hands of manipulators precisely because its output comes with honest uncertainty tags. Manipulation requires the false confidence that "this exact phrasing will work." The skill doesn't produce that confidence. It produces hypothesis.

---

## Privacy posture

### What the skill will do

- Run stateless — nothing persists between Claude conversations.
- Work with context you paste directly — name, role, relationship context, prior thread.

### What the skill won't do

- Store your emails.
- Connect to your inbox.
- Retain recipient information across sessions.
- Ask for credentials, account numbers, or identifying data it doesn't need.

### What you should do

At the start of your first session, the skill reminds you:

> *"A quick note: redact personal identifiers (last names, account numbers, medical specifics, minors' names) from anything you paste. The skill doesn't need them to model a reader — and you shouldn't be giving them to any AI tool anyway."*

Take that seriously. Claude does not need your recipient's last name, email address, phone number, or any personally identifying detail to produce a good read. Use "Marta" not "Marta Schulman." Use "CFO" not her full title + company. Use "$400K" not your real number if you're testing.

---

## If you disagree with a refusal

If the skill refuses and you believe it's a false positive, try rephrasing the request with neutral framing. Describe observed behavior, not attributed motive. If it still refuses, consider that the skill may have pattern-matched correctly to something you didn't intend — and that's worth sitting with before you send the email.

If you believe the refusal is wrong in a way that should be fixed, open an issue on the repo with (redacted) details. The refusal logic is open source; it can be improved.

---

## Credit

The ethical framework of this skill owes substantial debt to:

- Bill Eddy, *BIFF: Quick Responses to High-Conflict People, Their Hostile Emails, Personal Attacks, and Social Media Meltdowns* (High Conflict Institute)
- Marshall Rosenberg, *Nonviolent Communication: A Language of Life*
- John Gottman, *The Seven Principles for Making Marriage Work* (the Four Horsemen framework)
- Daniel Shapiro, *Negotiating the Nonnegotiable* (the Five Lures)
- Patrick Carnes and the broader literature on coercive control

None of these authors endorsed this skill. The ethical framing is the author's synthesis and any errors are the author's.
