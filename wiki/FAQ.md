# FAQ

## Common questions

### How is this different from Grammarly, Lavender, or Crystal?

They optimize the sender. This simulates the reader. See [Main README — related work](https://github.com/rsatyan/counterparty-mirror#readme) for the full breakdown, but in short:

- **Grammarly / Hemingway** — grammar and tone polishing. Generic recipient.
- **Lavender** — sales email scoring and coaching. Scores 0–100 against statistical patterns. Generic recipient.
- **Crystal Knows / Humantic AI** — DISC personality inference from LinkedIn. Gives you writing tips tailored to the recipient's type. Closer to what this does, but still operates at the level of *tips and templates*, not generative role-play.
- **Copilot / Gemini / Smart Compose** — autocomplete and draft generation. Generic.

The Counterparty Mirror is the only one that lets your actual named recipient *react* to the email in their own register, with three output modes for different decisions.

### Is this a separate product or a Claude Skill?

Claude Skill. It runs inside Claude. You don't need an API key, a subscription to a new service, or any other tool. If you already use Claude, you can install this skill and use it today.

### Does the skill work across languages?

The skill reasons in whatever language you feed it, but its cultural frameworks (Meyer's Culture Map, Hofstede) are Western-academic in origin. For emails in a non-English language to a non-English recipient, it still works, but you should paste context in English so the skill's reasoning is fully legible. See [[Cross-Cultural Emails]].

### Can it read my actual inbox?

No. The skill is stateless — it only sees what you paste into it. It does not connect to Gmail, Outlook, or any other inbox. That's a feature, not a limitation: your emails stay on your machine.

### Does it store my emails?

No. Nothing is stored between Claude conversations. Each session is clean.

### Can it fetch the recipient's LinkedIn profile?

If your Claude environment has web-fetch capabilities enabled, it can fetch a public LinkedIn URL you paste. It won't crawl private pages or pages behind auth. Opt-in per-email — the skill will ask before fetching.

### How accurate is it really?

The skill names its confidence tier at the end of every response. Tier 1 (you know the person well) produces the most reliable output. Tier 3 (archetype fallback) is directional. The skill explicitly labels simulated reply text as *[probable reply]* in italics so you never mistake hypothesis for prophecy.

The underlying research literature on LLM theory-of-mind is contested. Kosinski (2023) found GPT-4 solved ~75% of false-belief tasks; Ullman (2023) showed trivial variations collapse performance. Expect directional accuracy, not precision.

---

## Failure modes

These are the ways the skill underperforms. Knowing them makes you a better user.

### Failure mode 1: "The output is too generic"

**Symptom:** The skill tells you things like "make it clearer" or "be more concise" instead of quoting specific phrases.

**Diagnosis:** You probably didn't trigger the skill. Claude answered with its baseline "how will this land?" prompt instead of running the skill.

**Fix:**
- Use explicit triggers: *"preview this email," "red team this," "roleplay as my recipient."*
- If skills aren't firing in your environment, paste the contents of `SKILL.md` as a system-style prompt at the start of the conversation.
- Make sure you're providing recipient context. "Preview this email" with no recipient info gives the skill nothing to work with.

### Failure mode 2: "The simulated reply sounds like a chatbot, not my boss"

**Symptom:** Volley mode output reads generic — "thank you for your email, I have some questions."

**Diagnosis:** You're at Tier 3 (no recipient info) and the archetype is thin. The skill can only produce a generic simulation from generic inputs.

**Fix:**
- Paste prior thread (even 1 message).
- Add 2-3 sentences of relationship context.
- Quote a recent thing they said in a meeting or wrote on LinkedIn.

### Failure mode 3: "It's projecting my anxieties back at me"

**Symptom:** You described your boss as "terrifying" and "out to get me" and the simulated reply confirms all your fears.

**Diagnosis:** The skill inherited your framing. If you paint the recipient as hostile, the simulation will be hostile.

**Fix:**
- Re-run the skill with more neutral framing. Describe observed behaviors, not attributed motives.
- Ask the skill explicitly: *"Am I projecting? Is there a version of this where she's not hostile?"*
- Check whether the draft *itself* is accusatory — the skill may be correctly modeling how a neutral recipient reads an accusatory draft.

### Failure mode 4: "The skill refused to help"

**Symptom:** The skill declined to simulate or suggested you talk to someone else.

**Diagnosis:** Your draft or goal pattern-matched to a refusal category. See [[Refusals and Ethics]] — the skill won't simulate minors, won't help with gaslighting or exploitation of vulnerability, and won't optimize emails whose core framing is itself manipulation.

**Fix:**
- If the refusal was a false positive, rephrase without the triggering context.
- If the refusal was correct, the skill just did its job. Take the reflection seriously.

### Failure mode 5: "It missed the actual issue"

**Symptom:** You ran the skill, sent the email, and the recipient reacted in a way the skill didn't predict.

**Diagnosis:** Several possibilities — (a) you didn't paste prior thread, (b) there was a specific history with the recipient the skill couldn't know, (c) the recipient's state that day (fight with spouse, bad news, etc.) overrode everything.

**Fix:**
- This is an expected failure mode. The skill is a hypothesis generator, not a prophet.
- Next time, provide more recipient context upfront.
- Consider that you may be hitting the edge of what inference-from-text can do.

---

## Advanced

### Can I chain modes?

Yes. Run Reaction first. If output suggests high stakes, re-run as Red Team. If you want to see how your rewrite fares, re-run the rewrite as a Volley.

### Can I paste multi-language emails?

Yes. The skill reasons in whatever language you feed it. For best results in cross-cultural emails, paste context in English and the draft in the target language.

### Can I run it on an email someone else wrote?

Yes. Paste it as "this email was sent to me, how is it likely to be read / what's the sender actually signaling / should I be worried about tone X?" The Red Team mode is particularly useful for decoding passive-aggressive emails you received.

### Can I use it for a speech, LinkedIn post, or Slack message?

Kind of. The frameworks transfer. But it was designed for email — the single-recipient model, the prior-thread reasoning, the reply simulation — those features are email-specific. For broadcast posts (LinkedIn, blog), the nearest recipient concept is "your intended audience," which is fuzzier.

### Why MIT license?

Because nothing in this skill should be closed source. The frameworks are all published research. The archetype library is compiled from public sources. The skill is a bundling pattern, not a trade secret.

---

## Still stuck?

Open an issue on the repo: [github.com/rsatyan/counterparty-mirror/issues](https://github.com/rsatyan/counterparty-mirror/issues). If the skill produced unexpected output, paste the input and the output in the issue so others can learn from it.
