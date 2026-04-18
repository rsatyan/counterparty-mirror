# Voice-Marker Parsing Protocol

When the user pastes 2–3 prior messages from the recipient in the same thread, parse them for voice markers. This is the single highest-signal input available — a real sample of the recipient writing to the user always beats archetype inference.

## The nine markers to extract

Run through this list in order. Not every marker will be present in 2–3 messages; capture what's there.

### 1. Length median

- One-line replier? Paragraph replier? Essay replier?
- **What it tells you:** How much space the recipient expects you to take. Mismatching their length signals mismatched context.

### 2. Opener

- No greeting? First name only ("Marta —")? Formal ("Dear Ms. Chen,")? "Hey"?
- **What it tells you:** The register they've chosen for this relationship. Escalating the register (going from "Hey Sam" to "Samuel,") is usually a warning sign.

### 3. Closer

- "Best," "Thanks," "Cheers," no sign-off, initials only, "Sent from my phone"?
- **What it tells you:** Their energy in this thread. "Sent from my phone" thread-after-thread often means they're triaging, not engaging deeply.

### 4. Hedge rate

- Do they hedge ("I think," "maybe," "perhaps," "we could consider") or declare ("Do X. Here's why.")?
- **What it tells you:** The rhetorical register they expect. A declarative recipient will read your hedges as weak; a hedging recipient will read your declaratives as aggressive.

### 5. Question style

- Calibrated / open ("how might we…") or yes/no ("can you get this done by Friday?") or rhetorical ("why is this still not done?")?
- **What it tells you:** Rhetorical questions are almost always hostile, even when they're masked as curiosity.

### 6. Reply latency (if timestamps visible)

- Same-hour replies? Same-day? 48+ hours?
- **What it tells you:** Priority level of this thread in their mental stack. A 48-hour pattern going quiet to 10-minute replies is often the signal that stakes just changed.

### 7. Formatting and emoji use

- Plain text? Bulleted lists? Bold? Emoji? Which emoji?
- **What it tells you:** Their written persona. Someone who uses 🙏 and 🎉 regularly and then sends a plain-text reply is signaling something.

### 8. Attribution pattern

- Do they name credit ("Great work by [person]") or claim silently ("I've made the following changes")?
- **What it tells you:** Whether credit flow matters to them. This predicts how they'll read any credit language in your email.

### 9. Escalation signals

Watch for these specifically — they change the character of what's coming.

- **CC additions.** New names on CC (especially a boss or legal) = escalation.
- **Formal-register shift.** "Hey Satyan" → "Mr. Rajan" = escalation.
- **Timestamp shift.** Same-day replies going to "I'll get back to you next week" = withdrawal, not delay.
- **"Per my last email."** This phrase and its variants ("As discussed," "As I mentioned previously," "To reiterate") are near-universally read as passive-aggressive. If the recipient uses these, they're marking frustration in writing — usually with an intent to leave a paper trail.

## How to weight voice markers vs. archetype

If the user has provided prior thread:

- **Voice markers always outrank archetype.** If the archetype says "terse replies" but the prior thread shows paragraph replies, go with the thread.
- **Voice markers do not outrank explicit user context.** If the user says "she's friendly but the last meeting was tense," don't over-index on the friendly prior emails — the tension is the new signal.
- **Be specific about what you observed.** Not "she writes warmly" but "in the Nov 3 email she opened with 'Hi Sam!' and used 🙏 twice, and in her Dec 10 email she opened with 'Sam,' and used no emoji — that register shift matters here."

## What to do when prior thread is absent

If the user has no prior thread to paste (first email in a cold outreach, or a brand-new recipient):

- Say so in the confidence tag: `[No prior thread provided — modeling from role/context only.]`
- Do not fabricate voice. Archetype + context is a real read; it's just a thinner one.
- Ask once whether they have any public writing from the recipient (recent LinkedIn post, published article) that could substitute.
