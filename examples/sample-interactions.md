# Sample Interactions

Three worked examples showing the skill in action across modes, contexts, and persona tiers.

---

## Example 1 — Reaction Mode (Work, Tier 1)

### Input

> "Preview this email for me.
>
> **Recipient:** Marta, my CFO. I've worked with her 3 years, she's pushed back on my last two proposals for being 'light on payback math.' She reads email on her phone between meetings, Ivy MBA, former banker. No current unresolved tension, but she's getting impatient.
>
> **Prior thread:** None — this is the opening email of a new proposal.
>
> **Stakes:** Approval for the platform purchase this quarter, not punted to next.
>
> **Mode:** Reaction.
>
> **Draft:**
>
> Subject: ML Platform Proposal — $400K Investment
>
> Hi Marta,
>
> I wanted to walk you through our proposed investment in Acuity for our ML platform modernization initiative. As you know, we've been exploring options for replacing our legacy inference stack, and after six months of evaluation we've landed on Acuity as the right partner.
>
> The architecture is based on a modular microservices design that integrates with our existing data lake, supports real-time inference at scale, and includes a comprehensive governance layer. We believe this positions us well for the next 3-5 years of data infrastructure growth.
>
> The ask: $400K over 18 months, which we believe will unlock significant efficiency across engineering and reduce our inference costs meaningfully. Happy to walk you through the detailed spec whenever you have 30 minutes.
>
> Thanks,
> [User]"

### Skill output

**Skim.** Phone, between meetings. She sees "$400K" halfway down, scrolls up looking for a payback month, doesn't find one. Her thumb hovers over archive before she commits to a reply.

**Stick.** "$400K over 18 months. No payback number in the email." That's what she'll remember in the 3pm budget review, and it's what she'll quote to her boss when she punts the decision to next quarter.

**Skip.** The six-month evaluation sentence and the architecture paragraph. She'll defer those to her FP&A analyst if and when she decides to engage at all.

**Sting.** Three phrases will misfire, in order of severity. *"We believe will unlock significant efficiency"* — given her two prior pushes on exactly this issue, this is the sentence that will earn a terse reply. *"Reduce our inference costs meaningfully"* — "meaningfully" is the kind of word she has explicitly called out before. *"Happy to walk you through the detailed spec whenever you have 30 minutes"* — a former banker reads this as "I haven't done the work, please invest your time to do it for me." She will not take the meeting.

**Suggest.** One change matters more than all the others combined. Lead with the three-line ask: dollars, timeline, expected payback month. Put the architecture in an appendix or cut it entirely at this stage. Pre-empt her prior pushback by including a sensitivity range ("base case payback 11 months; downside case 22 months; model attached"). If you send this draft as-is, you will lose this proposal for the third consecutive time on the same missing element — not because the proposal is weak, but because you've made her ask for the payback math twice already and she won't ask a third time.

*[Person-level read, grounded in user context.]*

---

## Example 2 — Volley Mode (Sales, Tier 2)

### Input

> "Simulate the reply thread. I'm revising a follow-up email to a warm-intro VC after two months of silence.
>
> **Recipient:** Priya Menon, Partner at Sequoia India. Met her at a dinner in March via a mutual founder. She said "keep me posted on the next milestone." I haven't emailed since.
>
> **Public profile:** [LinkedIn URL provided]. Recently posted about her thesis on 'agentic fintech' and invested in two companies in that space in the last 6 months.
>
> **Prior thread:** Just her reply to my thank-you note in March: 'Great meeting you — keep me posted on the next milestone.'
>
> **Stakes:** Get to a partner meeting this quarter.
>
> **Mode:** Volley.
>
> **Draft:**
>
> Subject: Quick update — we crossed $1M ARR
>
> Hi Priya,
>
> Hope you've been well. Wanted to share that we just crossed $1M ARR this month, which felt like the right milestone to circle back on. We've grown 4x since we last spoke, closed our first two enterprise customers (Razorpay and CRED), and expanded the team to 12 including two key hires from Stripe.
>
> Given your recent thesis on agentic fintech, I think there's real alignment with what we're building. Would love to find 30 minutes in the next couple of weeks to share where we are and get your thoughts on the path ahead.
>
> Best,
> [User]"

### Skill output

**[probable reply 1]** *(same day, ~10pm, from phone)*

*"Congrats on the milestone — strong customer list. A few quick ones before we chat: what's your gross margin on the Razorpay deal, and was CRED an outbound or inbound? Also curious about team — which two from Stripe, and what are they owning?"*

`[Subtext: She's not saying yes to the meeting yet. She's running silent diligence by email to decide whether a meeting is worth her partner-level time. The Razorpay gross-margin question is the real filter — she wants to know if your pricing holds against a sophisticated enterprise buyer. The team question is a pattern-match on founder seriousness.]`

**[probable reply 2]** *(assuming you answer both cleanly)*

*"Helpful. Let me sync with [her partner name] this week. Week of the 29th work for a 45-min call? We'd want to cover ARR breakdown by customer, CAC payback, and how you're thinking about agentic infra moats specifically."*

`[Subtext: You're now in the pipeline. She's going to pitch you internally. The call is the actual decision gate, not a get-to-know-you. The three topics she named are the three axes her partnership will evaluate you on. The agentic-infra-moats line specifically is her telling you what the committee will push back on.]`

**Volley verdict.** Your draft gets you to the partner call — but only barely, and only if your answers to her Reply 1 are tight. Two changes would shift the trajectory. **First,** pre-empt her Razorpay gross-margin question in the original email by including ACV and either gross margin or take rate. She's going to ask anyway, and volunteering the harder number signals you know which question matters. **Second,** cut "get your thoughts on the path ahead" — it reads as asking for free mentorship, not a term sheet, and partners like Priya protect against that framing reflexively. Replace with a concrete next step: "We'd like to understand if Sequoia India is the right lead for our Series A." It's the difference between a coffee and a deal conversation, and it's the frame she prefers.

*[Role-level read with public-profile signal. Directional.]*

---

## Example 3 — Red Team Mode (Personal, Tier 3)

### Input

> "Red team this one before I send it.
>
> **Recipient:** Property management company, the 'landlord' is actually a regional manager named Derek I've never met. I just moved out of the apartment after 2 years. They kept $2,800 of my $3,200 security deposit.
>
> **Prior thread:** None — their move-out statement arrived in the mail and I'm replying to the address listed.
>
> **Stakes:** Get most of the deposit back without going to small claims.
>
> **Mode:** Red Team.
>
> **Draft:**
>
> Subject: Dispute — Security Deposit Return, Unit 4B
>
> Dear Derek,
>
> I received your move-out statement and I'm disputing the $2,800 deduction. The charges listed are unreasonable and many of the issues were pre-existing — the carpet stain in the bedroom was there when I moved in, and the 'wall damage' in the kitchen is normal wear and tear after two years. The lease is also unfair in several of its deduction policies.
>
> I've attached photos showing the condition of the apartment when I left, which clearly show it was in good shape. Your property manager Chloe was also incompetent throughout my tenancy and never responded to maintenance requests in a timely manner, which makes this deduction especially frustrating.
>
> I've consulted an attorney and I'm prepared to take this further if needed. Please remit the $2,800 by the end of the month.
>
> Regards,
> [User]"

### Skill output

**Archetype fallback:** *Transactional Landlord.* Derek is a regional manager running a book of properties as a cost center. He sees 20 of these disputes a quarter. He's not your friend and he's not your enemy — he's running a playbook.

**Objections he'll raise**

1. Your photos are dated after move-out. He'll claim the timestamps don't prove pre-existing condition — you'd have needed dated photos from move-in to prove that, and you don't appear to have them.
2. "The lease is unfair" is an opinion, not a legal argument. He'll ignore it entirely and note in his file that you raised it.
3. "I've consulted an attorney" with no named attorney and no specific statute cited reads as a bluff. He's seen this bluff before. If you had a lawyer, you'd have named one, or the lawyer would have written the letter.
4. "Normal wear and tear after two years" is the right argument, but you stated it as a conclusion, not a claim tied to your state's specific wear-and-tear statute. Without the cite, it's just your opinion vs. his.

**Misinterpretations — what he'll hear that you didn't say**

- *"I want the full $2,800 back."* Your email is ambiguous on whether you'd accept a partial settlement. He'll anchor at $0 concession precisely because you didn't name a number you'd accept.
- *"I'm opening hostilities."* The attorney line plus the "incompetent" personal attack reads as pre-litigation posture, not a request for resolution. He'll escalate by default — forward to their legal, slow-walk the response.
- *"I'm emotional about this."* The paragraph about Chloe shifts the email from a legal dispute to a personal grievance. He'll use that against you — "tenant's complaints appear to be personal" goes in the file.

**Gaps**

- No citation of your state's security-deposit statute (most states have one naming the maximum deduction, the itemization requirement, and the return deadline).
- No demand for an itemized accounting — most state statutes require one, and if they didn't provide it, that's an independent violation often worth 2x or 3x damages.
- No deadline for his response ("end of the month" is ambiguous — which month?).
- No named remedy if he doesn't comply ("I will file in small claims court on [specific date]").
- No request for statutory damages if applicable.

**Political landmines**

- Naming Chloe as "incompetent" forecloses the path of least resistance. She is likely the person who would have pushed for an informal settlement. You just made sure she won't.
- "Your lease is unfair" signals you'll be a difficult counterparty on the merits. Derek will match your energy.
- Attorney bluff with no name is a one-shot move and you just spent it. If you do retain counsel later, your first real attorney letter will carry less weight.

**Rewrite levers**

1. **Lead with the statute.** Cite your state's security-deposit return law by section number. Put this in line one of paragraph one. It changes the entire frame of the email from "disgruntled tenant" to "informed counterparty."
2. **State the ask and the deadline on one line.** "I am requesting a return of $2,400 of the $2,800 deducted by [specific date, 14 days out], failing which I will file in [county] small claims court." This makes it a business decision for him, not an emotional exchange.
3. **Separate 'deposit return' from 'management quality.'** The Chloe paragraph and the "unfair lease" line come out entirely. You can only litigate the deposit; everything else weakens your position.
4. **Drop the unnamed attorney reference or name one.** If you're bluffing, cut the line entirely — your statute cite does more work than a bluff. If you've actually consulted counsel, name them and their firm.

*[Archetype fallback — TRANSACTIONAL LANDLORD. Type-level, not person-level. I don't know Derek's specific tendencies; if you have his prior emails on any issue during your tenancy, pasting them would sharpen this considerably.]*
