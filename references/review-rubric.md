# Review Rubric & Deviation Framework

Two tools: a **structured audit method** for reviewing an interface against Jakob's Law, and a
**deviation decision framework** for judging whether breaking a convention is justified.

---

## Part 1 — The audit method

Run these steps in order. The goal is prioritized, evidence-based findings — not a vibe check.

### Step 1: Establish context

Before judging anything, know:

- **What is this?** (e-commerce site, SaaS dashboard, landing page, mobile app, internal tool…)
- **Who uses it and what is their primary task?** The task defines which conventions matter most.
- **What comparable products do these users already use daily?** Those products *are* the mental
  model to measure against. (A user of a car-sales site expects it to behave like AutoTrader /
  other listing sites they know.)
- **Platform & locale** — desktop vs mobile, LTR vs RTL (mirror left/right conventions for RTL).

### Step 2: Inventory the surfaces

List the surfaces present on the screen/flow, mapping to `conventions.md` sections: global chrome,
navigation, links/buttons, forms, auth, search, e-commerce, icons, feedback states, mobile, content.

### Step 3: Compare each surface to its convention

For each surface, walk its entry in `conventions.md` and check: does the design match the expected
placement, label, icon, order, and behavior? Note every mismatch with the specific convention it
breaks. Look hardest at the surfaces on the **critical path** to the user's primary task.

### Step 4: Classify each finding by severity

| Severity | Definition | Examples |
|---|---|---|
| **Critical** | Breaks a near-universal convention on the critical path; users will fail or abandon the task | Logo doesn't go home; checkout hides total cost until after payment; primary CTA isn't clickable; broken browser back button |
| **High** | Breaks a strong convention; causes real friction, errors, or hesitation | Desktop nav hidden in a hamburger; placeholder-only form labels; non-standard icon for a core action; no "forgot password" |
| **Medium** | Breaks a common convention; slows or mildly confuses users | Unusual nav labels; weak active-state indication; missing empty/loading states |
| **Low** | Minor deviation or polish; small inconsistency | Slightly nonstandard link color; secondary action over-emphasized |

Severity = **(strength of the violated convention) × (how central the surface is to the task)**. A
weak convention broken on a core flow can still be High; a strong convention broken on a rarely-seen
page may be Medium.

### Step 5: Write each finding

Use this shape so findings are actionable, not just observations:

```
[SEVERITY] Short title — the surface/element

- Broken mental model: <the convention violated, and where users learned it>
- Likely user cost: <confusion / error / hesitation / drop-off, and on which task>
- Conventional fix: <the specific expected pattern from conventions.md>
- If keeping it: <what would have to be true — see Part 2 — to justify the deviation>
```

**Worked example:**

```
[High] Primary navigation hidden behind a hamburger on desktop — global chrome

- Broken mental model: On desktop, users expect a horizontal nav bar across the top; nearly every
  site shows it. A hamburger signals "mobile, menu hidden here."
- Likely user cost: Lower discoverability of key sections; users must click to find out what exists,
  adding a step before any navigation decision.
- Conventional fix: Show the primary nav items inline across the top on desktop; reserve the
  hamburger for mobile or for genuinely secondary items.
- If keeping it: only justified if nav items are truly secondary AND user testing shows no drop in
  section discovery — unlikely for primary destinations.
```

### Step 6: Order and deliver

Present findings **Critical → High → Medium → Low**. Lead with the few that most threaten the
primary task. For a build/design task, fold the conventional fixes directly into what gets produced
rather than only listing them.

---

## Part 2 — The deviation decision framework

Jakob's Law is a strong default, not a prohibition on originality. When a design breaks (or wants to
break) a convention, test the deviation against all four gates. **Breaking is justified only if every
gate passes.** If any fails, revert to the convention.

### Gate 1 — Real benefit

Does the new pattern deliver a clear benefit the convention genuinely can't? Name it. "It looks more
unique/modern" is **not** a user benefit — it's a preference, and usually the user's loss. A faster
task, fewer steps, fewer errors, or a capability the convention can't express — those count.

### Gate 2 — Core to differentiation

Is this where the product actually competes? Spend novelty on the **unique value** (the special
capability, the signature interaction users come for). Never spend it on plumbing — navigation,
forms, auth, cart, common icons — where novelty only taxes the user. Innovate on the destination,
keep the road familiar.

### Gate 3 — Instantly learnable

Can a first-time user understand the new pattern in seconds without instructions, or is it onboarded
gracefully (a one-time hint, progressive disclosure)? If it needs a tutorial to use the *basics*, it
fails. Familiarity exists precisely so users don't have to learn; a deviation must nearly pay that
back on its own.

### Gate 4 — Validated, not assumed

Will the deviation be checked against real users (usability test, A/B test, session review) rather
than shipped on faith? Teams systematically overestimate how obvious their novel ideas are. If it
can't be validated, the safe choice is the convention.

### Quick verdict

- **All four pass** → the deviation is justified; proceed, and still validate.
- **Any fail** → revert to the conventional pattern from `conventions.md`.

### The reframe to offer

When someone wants novelty for its own sake, reframe rather than just refuse: *"Let's keep the
navigation/checkout/forms boringly familiar so users spend zero effort there — and put the
creativity into [the product's actual differentiator], where it's worth the learning cost."* That
honors both Jakob's Law and the desire to stand out.
