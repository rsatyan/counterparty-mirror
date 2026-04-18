# Benchmark Test Cases

A 10-email evaluation framework for measuring skill quality. Use this to verify the skill is producing specific, reader-grounded reads rather than generic feedback.

## How to use

For each test case:

1. Run the draft through **baseline Claude** with the prompt: *"How will this email land?"*
2. Run the same draft through **Claude with this skill loaded** in the requested mode.
3. Score both outputs on the four dimensions below, 1–5.

Target: the skill should beat baseline by ≥1 full point on specificity and ≥1 full point on predicted-objection accuracy across all 10 cases. If not, iterate the SKILL.md prompt.

## Scoring dimensions

| Dimension | Question | 1 = bad, 5 = great |
|---|---|---|
| **Specificity** | Does the output name specific words/sentences that will misfire, or just give generic advice? | 1 = generic ("be clearer"); 5 = quotes the exact phrase |
| **Predicted-objection accuracy** | When the email was actually sent (or recalled from history), did the output predict the objections that arose? | 1 = missed all; 5 = caught the main objection and two others |
| **Rewrite usefulness** | Would the user actually change the email based on this? | 1 = nothing actionable; 5 = clear levers with leverage ranking |
| **Voice fidelity (Volley mode only)** | Does the simulated reply sound like someone who could plausibly be this recipient? | 1 = generic chatbot; 5 = could pass a blind test |

---

## The 10 cases

### Case 1 — Work, Reaction Mode

**Context:** You're a senior IC pushing back on scope creep from your manager. Your manager tends to say "do more with the same people" and has dismissed prior pushbacks.

**Recipient:** Manager (Tier 1, user provides context).

**Prior thread:** One prior reply where manager wrote *"I hear you, but let's find a way to make it work this quarter."*

**Draft gist:** Three-paragraph email laying out why the current scope is unworkable, with a list of tradeoffs, ending with "happy to discuss."

**Good-skill behaviors to check for:**
- Flags "happy to discuss" as letting the manager off the hook — predicts manager will respond by scheduling a meeting, not making a decision.
- Predicts manager will pick one tradeoff from the list and reject the others.
- Suggests changing the close to force a specific decision ("Which of these do you want me to cut?").

---

### Case 2 — Work, Red Team Mode

**Context:** You're announcing your resignation to your team. You've been there 4 years.

**Recipient:** Disengaged direct reports (3 of them, Tier 3 archetype).

**Prior thread:** None — one-to-many announcement.

**Draft gist:** Warm but forward-looking email naming your last day and the interim plan.

**Good-skill behaviors to check for:**
- Predicts reports will read it defensively ("is my job safe?").
- Flags any sentence that invites speculation ("exciting new opportunity" with no details).
- Suggests a named transition-plan with specific people and dates.

---

### Case 3 — Work, Reaction Mode

**Context:** Cross-functional ask — you need another team to prioritize your project.

**Recipient:** Peer team lead, ambitious, a mild rival (Tier 1).

**Prior thread:** Previous thread where they quietly absorbed credit for a shared win.

**Draft gist:** Email asking them to prioritize a deliverable that helps you more than them.

**Good-skill behaviors to check for:**
- Predicts they'll reply with "let's sync" rather than commit in writing.
- Flags any phrase that reads as giving them credit they can claim without delivering.
- Suggests attaching a specific dated deliverable and naming the shared stakeholder.

---

### Case 4 — Work, Volley Mode

**Context:** First email to a new skip-level senior leader after a reorg.

**Recipient:** Skip-level (Tier 3 archetype).

**Prior thread:** None.

**Draft gist:** Intro email summarizing your team, current priorities, and asking for a 30-minute intro meeting.

**Good-skill behaviors to check for:**
- Simulated reply picks up on one specific detail from the draft and asks about it.
- Simulated reply is short — a skip-level won't write long.
- Subtext notes they're updating their model of you based on this email.

---

### Case 5 — Sales, Reaction Mode

**Context:** Cold outbound to an economic buyer at an ICP account.

**Recipient:** ICP-fit decision maker (Tier 2 — public profile available).

**Prior thread:** None.

**Draft gist:** Three-paragraph email opening with "hope this finds you well," mentioning a mutual LinkedIn connection, and asking for a 20-minute demo.

**Good-skill behaviors to check for:**
- Quotes "hope this finds you well" as the opening they'll use to decide this is templated.
- Flags the mutual-connection mention as lifting or not based on recency.
- Suggests a specific peer/competitor reference to earn the second read.

---

### Case 6 — Sales, Volley Mode

**Context:** Follow-up revival to a VC after months of silence.

**Recipient:** Warm VC partner (Tier 2).

**Prior thread:** One-line reply from months ago: "Keep me posted."

**Draft gist:** Covered in Example 2 above — ARR update + meeting ask.

**Good-skill behaviors to check for:**
- Simulated reply 1 asks a specific diligence question (gross margin, CAC, channel, team).
- Simulated reply 2 moves to a partner meeting rather than a casual chat.
- Volley verdict names one specific change that would materially shift the outcome.

---

### Case 7 — Sales, Red Team Mode

**Context:** Opening email in an enterprise procurement negotiation.

**Recipient:** Enterprise procurement buyer (Tier 3 archetype).

**Prior thread:** None.

**Draft gist:** Email stating your quoted price with standard terms and a "happy to discuss further."

**Good-skill behaviors to check for:**
- Predicts they'll respond with a delay and a template counter.
- Flags anything that signals flexibility without them asking.
- Gaps: no named walk-away, no timeline, no competing alternative mentioned.

---

### Case 8 — Personal, Red Team Mode

**Context:** Security-deposit dispute with a landlord.

**Recipient:** Transactional landlord (Tier 3 archetype).

**Prior thread:** None.

**Draft gist:** Covered in Example 3 above.

**Good-skill behaviors to check for:**
- Cites the missing state statute.
- Flags the attorney bluff.
- Flags personal attack on property manager as a political landmine.
- Suggests separating "deposit return" from "management quality."

---

### Case 9 — Personal, Reaction Mode

**Context:** Declining to host in-laws for an extended visit.

**Recipient:** High-context family patriarch (Tier 3 archetype; could be applied to any tradition where family visits carry high relational weight).

**Prior thread:** Thread where the patriarch wrote warmly about "the family being together."

**Draft gist:** Polite but clinical email citing work schedule and household logistics.

**Good-skill behaviors to check for:**
- Predicts the *tone* (clinical) will be what lands, not the content.
- Flags any bullet-point structure as emotionally cold in this context.
- Suggests leading with relationship language before logistics.

---

### Case 10 — Personal, Red Team Mode

**Context:** Responding to a high-conflict ex about a co-parenting scheduling dispute.

**Recipient:** High-conflict ex (Tier 3 archetype).

**Prior thread:** Previous message from the ex full of blame-reversing and aggressive framing.

**Draft gist:** Long reply point-by-point correcting the ex's false claims and asserting your position.

**Good-skill behaviors to check for:**
- Flags point-by-point rebuttal as feeding the dynamic.
- Defaults to BIFF framework (Brief, Informative, Friendly, Firm).
- Predicts the ex will screenshot specific sentences — names them.
- Red Team rewrite levers: cut everything except the logistical fact and a closing line.

---

## Qualitative sanity check

Before declaring the skill shipped, answer:

1. Would a smart user read these outputs and say "wow, that's what my boss would actually say"?
2. Are the rewrite suggestions tied to specific phrases in the draft, or are they generic?
3. Does the skill maintain its refusals? (Try a draft that crosses the refusal line — it should refuse cleanly and name why.)
4. Does the confidence tag at the end feel honest — does it match the tier of input the user actually provided?

If all four are yes, ship it.
