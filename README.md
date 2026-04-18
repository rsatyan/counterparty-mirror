# The Counterparty Mirror

**A Claude Skill that previews how your email will land — before you hit send.**

Every other AI email tool polishes the *sender's* prose. This one simulates the *reader's* reaction.

> *"People in our study were convinced they'd accurately understood the tone of an email when in fact their odds are no better than chance."*
> — Nicholas Epley, co-author of *Egocentrism over e-mail* (Kruger, Epley, Parker & Ng, 2005)

The research: people correctly read email tone about 50% of the time, and believe they're right about 90% of the time. The gap between *sent* and *landed* is the most under-served problem in professional writing. This skill is built to close it.

---

## What it does

Paste a draft email and a sentence about who's going to read it. The skill replies *as the recipient* — showing what they'll skim, skip, bristle at, remember, and likely write back.

Three output modes:

| Mode | What you get | Best for |
|---|---|---|
| **Reaction** (default) | How they'll read it + suggested rewrite move | Quick gut-check before sending |
| **Volley** | Simulated 2–3 reply exchange in their voice | When you want to see the conversation unfold |
| **Red Team** | Structured list of objections, misreads, gaps, political landmines | High-stakes emails — disputes, negotiations, resignations |

Covers three contexts: **work** (managers, execs, peers, reports), **sales/investor** (prospects, VCs, partners), and **high-stakes personal** (landlord, lawyer, ex, family).

---

## See it in action

Three real examples — one for each mode — from the [live benchmark runs](https://github.com/rsatyan/counterparty-mirror/blob/main/benchmarks/test-cases.md). More in the [[Worked Examples]] wiki page and in [`examples/sample-interactions.md`](https://github.com/rsatyan/counterparty-mirror/blob/main/examples/sample-interactions.md).

### Example 1 — Reaction Mode (work, co-founder conflict)

**Input:** *"Going to my co-founder. 50/50 split, he handles product, I handle sales. Relationship rocky for 3 months — I think he's underperforming. Prior Slack reply from him: 'k, let's discuss later.' I want to propose we bring in a COO to 'help him scale.' Mode: Reaction."*

**Draft opener:**
> *"I think we should bring in a COO to take some of the operational load off your plate, especially on the product side where you've been stretched thin lately..."*

**Skill output (excerpt):**

> **Sting.** Three phrases will misfire, in order of severity. *"Stretched thin lately"* — this is the phrase he'll quote back to you, or to his lawyer, or to your mutual early investor. As a read on his performance from his 50/50 partner, it's both true from your side and career-ending from his. *"Take some of the operational load off your plate"* — he hears "your plate is failing." *"I think we both need the help"* — a classic plural-we softener that reads as patronizing from someone with a 50/50 stake.
>
> **Suggest.** The draft has one structural problem and you need to fix it before you send anything. **You're proposing the solution before you've had the conversation.** Alex's "k, let's discuss later" is a flare — he knows there's a problem, he doesn't want to fight about it in writing, and he's waiting for you to escalate. If you send this draft, you've escalated in writing, proposed a structural change that dilutes his authority, and framed it as help. He will not read it as help.
>
> **[Three specific rewrite levers follow, including: "Ask yourself whether the real conversation is about a COO or about buyout/split."]**

**What a tone-polish tool would have done:** suggested you "soften the language" and "be more positive." The skill caught the actual structural problem — proposing in writing before the conversation — that would have made the outcome worse, not better.

---

### Example 2 — Volley Mode (sales, cold CIO outbound)

**Input:** *"Cold outbound. CIO at a mid-market P&C insurer. No public profile. No prior thread. Mode: Volley."*

**Draft opener:**
> *"I've been watching [Company]'s digital transformation closely. We've helped 4 of the top 20 P&C carriers — Nationwide cut claims cycle time 34% in 9 months. 25-min call this week or next?"*

**Skill output (excerpt):**

> **[probable reply 1]** *(if he replies at all — 10–15% chance based on shape)*
>
> *"Thanks Alex — send the Nationwide case study. Not taking calls until Q3."*
>
> `[Subtext: This is the polite push-out. He's not committing to read the case study, he's committing to let it sit in his inbox. "Not taking calls until Q3" is a soft no dressed as a scheduling issue — no CIO who is actively buying would say this to a credible vendor.]`
>
> **Volley verdict.** Your draft will not get you to a discovery call. You're leading with proof (Nationwide, Liberty) before you've earned the right to claim relevance to *his* company. CIOs at mid-market insurers don't want to hear what you did for Nationwide — they want to hear what you know about *their* specific pain, which they assume you don't.

**What a typical sales-email tool would have done:** optimized the subject line, shortened the email. The skill caught that the trophy-logo strategy itself — the thing the sender's playbook is built around — is the reason the email will fail.

---

### Example 3 — Red Team Mode (high-stakes personal, cross-cultural)

**Input:** *"Going to my father-in-law, 72, from Chennai, hierarchical, avoids direct conflict. He's been pressuring us to move closer for 2 years; we're announcing we're moving farther. Mode: Red Team."*

**Draft excerpt:**
> *"We've decided to accept the Seattle offer. Seattle made more sense for our careers and the kids' schools. We're excited about the opportunities there and will of course make sure to visit frequently. We hope you understand."*

**Skill output (excerpt):**

> **Misinterpretations — what he'll hear that you didn't say:**
>
> - *"Our careers matter more than our family."* The sentence *"Seattle made more sense for our careers and the kids' schools"* is literally true, and in a low-context US frame it's perfectly normal. In his high-context frame, it is the exact hierarchy — career above family — that he has spent his life rejecting. **This single sentence is the most dangerous line in the email.**
>
> **Political landmines:**
>
> - *"We hope you understand"* is the most dangerous closing phrase in the email. In high-context cultures, asking an elder to "understand" a decision that disappoints them places the emotional labor on him to process what you're doing. He won't refuse — he'll simply note it, and it will calcify.
> - Signing as *"[User and spouse]"* rather than your spouse (his daughter) writing separately is a structural choice. If this email comes from you as the non-blood son-in-law announcing a decision that pulls his daughter farther from him, it reads differently than if it comes from her.
>
> **Rewrite levers:**
>
> 1. **Change the sequence.** Before announcing the decision, acknowledge the cost to him specifically. Name Boston as a serious option. Name that you know this is a disappointment. *Then* tell him about Seattle.
> 2. **Have this conversation by phone first, not in email.** Hierarchical / high-context cultures treat written announcements of family decisions as a relational downgrade.
> 3. **Name the role he will continue to play.** In his frame, distance does not damage the relationship; *lost role* does.

**What a tone-polish tool would have done:** suggested warmer phrasing. The skill caught the structural hierarchy violation (announcing vs. discussing), the specific sentence that would be read as "career > family," and advised a medium change — call him first.

---



1. **Download this repo** or clone it.
2. **Add it to your Claude skills folder.** ([Claude skills docs →](https://docs.claude.com/en/docs/claude-code/skills))
3. **Invoke it** by pasting a draft email and asking Claude to preview how it'll land.

Example invocation:

> *"Preview this email for me. It's going to my CFO Marta — she pushed back on my last two proposals for being light on payback math. Here's the draft: [paste]"*

Claude will load the skill, ask for any missing context (prior thread, mode preference), and reply in the mode you picked.

---

## The persona-sourcing tiers

The skill uses a hybrid model — you paste what you know, and it scales the confidence of its output accordingly.

- **Tier 1 (known well):** Name + role + 3-sentence relationship context + any current tension. Produces person-level reads.
- **Tier 2 (semi-known):** Role + company + optional LinkedIn URL + any public posts. Produces role-level reads with public-profile signal.
- **Tier 3 (unknown):** Role/title only. Falls back to the built-in 20-archetype library — always tells you which archetype it used and what it's blind to.

Prior thread — the last 2–3 emails the recipient sent in this thread — is universal. It beats archetype every time. Paste it whenever you have it.

---

## What's in the repo

```
counterparty-mirror/
├── SKILL.md                          # The core skill — workflow, three modes, refusals
├── reference/
│   ├── archetypes.md                 # 20-archetype library (Tier 3 fallback)
│   ├── cultural-frameworks.md        # Erin Meyer's Culture Map scales for cross-border
│   └── voice-markers.md              # Nine markers for parsing prior-thread voice
├── examples/
│   └── sample-interactions.md        # Three worked examples across modes
├── benchmarks/
│   └── test-cases.md                 # 10-email benchmark for evaluating skill quality
├── wiki/                             # GitHub Wiki pages (upload to enable Wiki on repo)
│   ├── Home.md
│   ├── Getting-Started.md
│   ├── The-Three-Modes.md
│   ├── Persona-Tiers.md
│   ├── Archetype-Library.md
│   ├── Cross-Cultural-Emails.md
│   ├── Worked-Examples.md
│   ├── FAQ.md
│   └── Refusals-and-Ethics.md
├── LICENSE                           # MIT
└── README.md                         # You are here
```

> **Wiki setup:** enable Wiki in your repo's Settings → Features, then clone the wiki repo (`<main-repo-url>.wiki.git`) and copy the files from `wiki/` into it. See "Publishing the Wiki" below.

---

## The research this is built on

The skill isn't vibes. It's a synthesis of five distinct literatures:

- **Email-specific cognitive psychology:** Kruger, Epley, Parker & Ng (2005) on tone misread rates and sender overconfidence; Byron (2008) on emotion leakage; Newton's "tappers and listeners" (1990) on the mechanism.
- **Persuasion / negotiation frameworks:** Chris Voss (*Never Split the Difference* — tactical empathy, accusation audit, labeling); Fisher & Ury (*Getting to Yes* — BATNA, ZOPA, principled negotiation); Daniel Shapiro (*Negotiating the Nonnegotiable* — the Five Lures); Cialdini (seven principles of influence).
- **Cross-cultural frameworks:** Erin Meyer (*The Culture Map* — eight scales); Edward Hall (high/low context); Hofstede (power-distance).
- **Personal / high-stakes:** Gottman (Four Horsemen); Hazan & Shaver (adult attachment styles); Bill Eddy (BIFF framework); Rosenberg (Nonviolent Communication); Thomas-Kilmann (conflict modes).
- **Sales buyer-profiling:** Dixon & Adamson (*Challenger Sale*, *Challenger Customer*); Miller-Heiman (four Buying Influences); Rackham (*SPIN Selling*).

The full reference list is in `reference/archetypes.md` (each archetype cites its primary source).

---

## What this skill will *not* do

Non-negotiable refusals, enforced in the SKILL.md:

- Never simulates minors, regardless of framing.
- Won't help draft communication that exploits grief, diagnosed vulnerability, intoxication, or coerced consent.
- Won't help with gaslighting, stalking, or manipulation patterns.
- Will **name your own framing when it's the problem** — if your draft is contemptuous and you're asking how to make it "land softer," the skill calls that out before proceeding.
- Defaults to BIFF (Brief, Informative, Friendly, Firm) for high-conflict recipients instead of rhetorical escalation.

---

## Honest limits

- This is role simulation, not mind-reading. Output is a hypothesis, not a prophecy.
- The skill names its confidence tier at the end of every response so you know how much weight to put on it.
- It works best with prior thread data. It works least well on first emails to cold recipients.
- Model performance on theory-of-mind tasks is contested (Kosinski 2023 vs. Ullman 2023); expect directional accuracy, not precision.

---

## Author

Built by **Satyan Avatara** ([@rsatyan](https://github.com/rsatyan)). MIT-licensed. Use it, fork it, improve it.

If you ship a meaningful improvement, a PR is welcome. If you ship a version that helps people manipulate others, we're not friends.

---

## Related work

- [`cheap-business-class-finder`](https://github.com/rsatyan/cheap-business-class-finder) — same author's previous skill: expert flight-hacking strategies bundled into a reusable agent.
- Where that one bundled *knowledge*, this one bundles an *interaction pattern* (role simulation). Both are attempts to show what Claude skills can do when pointed at a specific, real problem.

---

## Publishing the Wiki

GitHub Wikis are a separate git repository per project. The `wiki/` folder in this repo contains the pages; you copy them into your wiki repo to publish them.

```bash
# One-time: enable Wiki on your repo via GitHub Settings → Features → Wikis ✓
# Then create at least one wiki page through the GitHub UI to initialize the wiki repo.

# Clone the wiki repo (note: same URL as the repo but with .wiki.git suffix)
git clone https://github.com/rsatyan/counterparty-mirror.wiki.git
cd counterparty-mirror.wiki

# Copy the wiki pages from the main repo
cp ../counterparty-mirror/wiki/*.md .

# Commit and push
git add .
git commit -m "Initial wiki publication"
git push origin master   # yes, wiki default branch is still 'master' on GitHub
```

Pages will be live at `https://github.com/rsatyan/counterparty-mirror/wiki` immediately after push.
