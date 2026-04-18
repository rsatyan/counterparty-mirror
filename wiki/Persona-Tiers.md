# Persona Tiers

The skill uses a tiered model for sourcing recipient information. You give it what you have; it scales the confidence of its output accordingly.

## Why tiers matter

A skill that pretends to know your boss when you've only given it "my boss" produces confident nonsense. A skill that refuses to help until you've filled out a detailed personality assessment is annoying and unusable. The tiered model splits the difference: use what you have, name what's missing.

## The three tiers

### Tier 1 — Known well

**What you provide:**

- Recipient's name
- Their role
- A 3-sentence relationship context
- Any current tension or dynamic

**Example:**

> *"My CFO Marta. I've worked with her 3 years. She's pushed back on my last two proposals for being 'light on payback math' and she reads email on her phone between meetings. No active conflict, but she's running out of patience."*

**What you get:** A **person-level read**. The skill will reason about Marta specifically, weighing her known patterns, the quoted prior feedback ("light on payback math"), and the specific dynamic you named.

**Confidence tag:** `[Person-level read, grounded in user context.]`

---

### Tier 2 — Semi-known

**What you provide:**

- Recipient's role and company
- Optionally a LinkedIn URL
- Optionally any public writing they've done (recent post, blog, published article)

**Example:**

> *"Priya Menon, Partner at Sequoia India. Met once at a dinner. Her recent LinkedIn post was about her thesis on 'agentic fintech.' She invested in two companies in that space in the last 6 months."*

**What you get:** A **role-level read with public-profile signal**. The skill will reason from her role, her public writing, and known patterns of her archetype — but it cannot know her private quirks.

**Confidence tag:** `[Role-level read with public-profile signal. Directional.]`

---

### Tier 3 — Unknown

**What you provide:**

- Role or title only ("CFO at a Series C fintech," "property manager," "opposing counsel")

**What you get:** An **archetype fallback**. The skill matches your recipient to the closest of 20 built-in archetypes and always tells you which one. This is the thinnest read — type-level, not person-level — and the skill will be explicit about what it can't see.

**Confidence tag:** `[Archetype fallback — {ARCHETYPE_NAME}. Type-level, not person-level.]`

**The 20 archetypes:**

- **Work / Corporate (12):** Skeptical CFO, VC Associate / Gatekeeper, General Counsel, Engineering VP, Conflict-Averse Middle Manager, Overwhelmed C-Suite Executive, Chief of Staff, Board Member, Disengaged Direct Report, Ambitious Peer / Rival, HR Business Partner, Skip-Level Senior Leader
- **Sales / Investor (4):** Enterprise Procurement Buyer, Warm VC Partner, Cold Prospect / ICP Decision-Maker, Angel / Operator Investor
- **Personal / High-Stakes (4):** Transactional Landlord, Conflict-Averse Parent, High-Conflict Ex / Opposing Counsel, High-Context International Executive

Full details in the [[Archetype Library]] page.

---

## The universal input: prior thread

**Regardless of tier**, always paste the last 2–3 messages the recipient sent you in this thread if you have them. The skill will parse for voice markers:

- Length median (one-liner vs. paragraph writer)
- Opener and closer
- Hedge rate (hedging vs. declarative)
- Question style (open vs. yes/no vs. rhetorical)
- Reply latency pattern
- Formatting and emoji use
- Attribution patterns
- Escalation signals ("per my last email," CC additions, formal-register shifts)

**Prior thread beats archetype every time.** A real sample of the recipient writing to you is always more reliable than a type-level inference.

---

## The decision logic (what the skill does internally)

The skill weights signals in this order:

1. **Explicit user context** (Tier 1) outranks everything below.
2. **Prior-thread voice markers** outrank archetype.
3. **Public profile signal** (Tier 2) outranks archetype.
4. **Archetype fallback** (Tier 3) is the base layer — used when nothing higher is available.

Example: If you give Tier 1 context ("my CFO pushed back twice on payback math") AND paste prior thread AND the archetype would be "Skeptical CFO," the skill uses your explicit context as the anchor, the prior thread as the voice model, and the archetype only as light texture.

---

## What changes across tiers

| Aspect | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| **Output specificity** | Names specific past feedback, current tension | Names role-based filters and public writing style | Names archetype and types, more generic |
| **Voice fidelity (Volley mode)** | Can simulate in-character replies | Can simulate role-appropriate replies | Generic archetype voice |
| **Rewrite leverage** | High — can target specific known triggers | Medium — can target role patterns | Low-medium — can only target archetype patterns |
| **Confidence tag** | "Person-level read" | "Role-level read, directional" | "Archetype fallback, type-level" |

---

## Custom archetypes

You can define your own archetype per session by pasting a block in this structure:

```
CUSTOM ARCHETYPE: [name]
- Read: [2-3 sentences]
- Filters: [top 3]
- Triggers: [top 3]
- Reply pattern: [typical shape]
```

The skill will treat your custom archetype as authoritative for that session. Useful when the 20 built-in archetypes don't match your specific recipient type (e.g., "regional clinic administrator," "stage-4 series startup angel investor who used to be an operator at Stripe").

---

## When to escalate tiers

If your first run at Tier 3 didn't produce specific enough output to be useful, escalate:

- **Add prior thread** (even 1 message helps a lot)
- **Add a LinkedIn URL** or a recent quote from the person
- **Add 2-3 sentences of relationship context** — the minimum for Tier 1

You almost never need to do exhaustive research. 30 seconds of pasted context typically produces 10x better output than no context.
