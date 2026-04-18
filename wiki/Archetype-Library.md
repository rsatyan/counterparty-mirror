# Archetype Library

Twenty research-grounded archetypes the skill falls back on when you give it only a role or title (Tier 3).

Each archetype has:

- **Read** — three sentences on how this person approaches email
- **Filters** — what they scan for
- **Triggers** — what makes them bristle or disengage
- **Reply pattern** — typical shape and timing

For the full detailed entries, see [`reference/archetypes.md`](https://github.com/rsatyan/counterparty-mirror/blob/main/reference/archetypes.md) in the main repo.

## The library

### Work / Corporate (12)

1. **Skeptical CFO** — reads like an auditor; wants specific dollar asks with payback math
2. **VC Associate / Gatekeeper** — filters out, not in; 15 seconds on a phone
3. **General Counsel** — reads every email as a potential Exhibit A
4. **Engineering VP** — BS-detector calibrated by a thousand vendor decks
5. **Conflict-Averse Middle Manager** — reads three times: once for content, twice for politics
6. **Overwhelmed C-Suite Executive** — 10 seconds on a phone between meetings
7. **Chief of Staff** — filters everything for the principal
8. **Board Member** — strategic altitude, reputational lens
9. **Disengaged Direct Report** — reads defensively, scans for PIP signals
10. **Ambitious Peer / Rival** — scans for credit flow and territory signals
11. **HR Business Partner** — compliance first, documentation lens
12. **Skip-Level Senior Leader** — limited data points, each email updates their model of you disproportionately

### Sales / Investor (4)

13. **Enterprise Procurement Buyer** — process-first, leverage-mining
14. **Warm VC Partner** — reads for thesis fit and team signals
15. **Cold Prospect / ICP Decision-Maker** — 3-second triage, inbox is hostile territory
16. **Angel / Operator Investor** — founder quality over market

### Personal / High-Stakes (4)

17. **Transactional Landlord** — not your friend, running a small business
18. **Conflict-Averse Parent** — tone first, content second
19. **High-Conflict Ex / Opposing Counsel** — mines for screenshot-able phrases; default to BIFF
20. **High-Context International Executive** — reads between lines, harmony and hierarchy first

## Adding custom archetypes

You can define your own archetype per Claude session by pasting a block in this structure:

```
CUSTOM ARCHETYPE: [name]
- Read: [2-3 sentences]
- Filters: [top 3]
- Triggers: [top 3]
- Reply pattern: [typical shape]
```

The skill will treat your custom archetype as authoritative for that session.

## When to ignore the archetype

When you have Tier 1 or Tier 2 context, the archetype takes a back seat. Explicit user context always outranks type-level inference, and prior thread voice markers always outrank archetype. See [[Persona Tiers]] for the full weighting logic.

## Want to add a new archetype to the core library?

Open a pull request on the repo. Include:

- A primary source (book, researcher, published framework)
- At least three real-world examples where this archetype would be distinguishable from the existing 20
- Filters, triggers, and reply pattern in the existing format

Archetypes that are just personality-test types (ENTJ, Type 8, etc.) won't be merged — the library is built around role-in-context patterns, not personality traits. But a well-sourced role archetype that's missing (e.g., "non-profit program officer," "government procurement officer," "investigative journalist") is a fair candidate.
