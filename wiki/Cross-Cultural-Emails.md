# Cross-Cultural Emails

When the recipient is from a different culture, uses a different working language, or operates in a meaningfully different org culture from the sender, the skill applies **Erin Meyer's Culture Map** framework on top of everything else.

See [`reference/cultural-frameworks.md`](https://github.com/rsatyan/counterparty-mirror/blob/main/reference/cultural-frameworks.md) in the main repo for the full reference.

## When the skill activates cultural reads

The skill will ask for cultural context (country, working language, org type) when it detects:

- A name that may signal non-sender cultural background
- A company based in a different country
- Explicit mention from the user ("I'm in NYC, she's in Tokyo")
- An email register that suggests the user is navigating a cultural gap

When in doubt, provide cultural context up front. It's the single most valuable piece of information for cross-border emails after prior thread.

## The eight Culture Map scales

| Scale | Left pole | Right pole |
|---|---|---|
| **Communicating** | Low-context (US, NL, DE, AU) | High-context (JP, KR, CN, IN, SA) |
| **Evaluating** | Direct negative feedback (NL, RU, DE, FR, IL) | Indirect negative feedback (US, UK, IN, JP) |
| **Persuading** | Principles-first (FR, DE, RU) | Applications-first (US, UK, AU) |
| **Leading** | Egalitarian (DK, SE, NL) | Hierarchical (JP, KR, RU, IN, MX) |
| **Deciding** | Consensual (JP, SE, DE) | Top-down (CN, IN, RU, NG) |
| **Trusting** | Task-based (US, UK, NL, DK) | Relationship-based (CN, BR, SA, NG, IN) |
| **Disagreeing** | Confrontational (FR, IL, RU, NL) | Avoids confrontation (JP, TH, ID, MX) |
| **Scheduling** | Linear-time (DE, JP, US, UK) | Flexible-time (IN, BR, NG, SA) |

**Critical:** positions are relative. The US reads as indirect next to the Netherlands but as direct next to Japan. The skill compares *sender's* position to *recipient's* position on the scales that matter for the specific email.

## How cross-cultural reads show up in output

When cross-cultural dimensions are active, you'll see:

- **Quoted phrases flagged as misfiring on a specific scale.** Example: *"The sentence 'we need to decide by Friday' will read as aggressive on the Scheduling scale given his flexible-time frame."*
- **Suggestions that localize the register**, not just the tone. Example: *"For a hierarchical recipient, copy his subordinate rather than going direct to him."*
- **Explicit reference to Meyer's framework** at the end of the output, so you can look up the scales that drove the read.

## Example patterns

### US sender → Japanese recipient

The gap is on four scales: Communicating (low → high context), Evaluating (indirect is American default, even more indirect in Japan), Disagreeing (Americans tolerate, Japanese avoid), Trusting (task-based vs. relationship-based).

Common misfires:
- Ending with "let me know your thoughts" — in Japan, silence or "we will consider" both mean "no."
- Starting with the ask — the email should start with relationship acknowledgment.
- Using "I" statements — Japanese corporate communication is collectivist.

### Dutch sender → American recipient

The gap is on two scales: Evaluating (Dutch are directly direct; Americans are indirectly direct) and Leading (Dutch are egalitarian; Americans are more hierarchical than Dutch).

Common misfires:
- Dutch "this doesn't work" will read as aggressive to Americans, who expect "I have some concerns…" as the opener for the same content.
- Dutch skipping hierarchy reads fine to Dutch, intrusive to Americans.

### Indian sender → American recipient

The gap is on three scales: Trusting (relationship-based vs. task-based), Deciding (more top-down in India vs. consensus-ish in US), Scheduling (flexible-time vs. linear-time).

Common misfires:
- Indian warm relational opener ("How is your family?") reads as odd to a task-based American counterpart in B2B.
- Indian "EOD Friday" reads as aspirational in Indian frame, as a commitment in American frame — missed deadlines that feel fine to the Indian side read as broken promises to the American side.

### Chinese sender → German recipient

The gap is huge on multiple scales: Communicating, Evaluating, Trusting, Disagreeing, Scheduling. Almost every default register will misfire in one direction.

Common misfires:
- Chinese high-context softening reads to Germans as vague or evasive.
- German directness reads to Chinese as rude or face-threatening.

## What cultural reads don't do

- **They don't stereotype.** A Japanese founder who did her MBA at Wharton and runs a Tokyo startup with an American co-founder will not read like the Japan position on the Culture Map. Prior thread voice markers always outrank country averages.
- **They don't project sender frame onto recipient.** The skill's job is to model the recipient's frame, not the sender's.
- **They don't treat any position as morally better.** There's no "right" position on any scale — only mismatches.

## For really high-stakes cross-cultural emails

Run Red Team mode, not Reaction. Cross-cultural emails are the exact class of email most likely to fail in ways the sender can't see. Red Team surfaces the landmines systematically, which matters more when you can't rely on your own cultural intuition for the read.

## Other frameworks the skill draws on (lighter touch)

- **Edward Hall's high/low context** (1976) — intellectual ancestor of Meyer's Communicating scale.
- **Geert Hofstede's power-distance index** — useful for predicting whether formality reads as respect or as distance.
- **Bill Eddy's BIFF** — Brief, Informative, Friendly, Firm — the default for high-conflict emails across cultures.
