# Jacobs Law UX

A [Claude Code](https://docs.claude.com/en/docs/claude-code) **skill** that grounds UX design and
review in **Jakob's Law of UX**:

> Users spend most of their time on *other* sites and apps. This means users prefer a product to
> work the same way as all the other products they already know.
> — Jakob Nielsen, Nielsen Norman Group

> **Note on the name:** the law is named after **Jakob** Nielsen, so the principle is correctly
> "Jakob's Law." This repo keeps the "Jacobs Law UX" name by request; the skill and its content use
> the correct spelling throughout.

## What it does

When you ask Claude to design, build, review, critique, or redesign any interface — a website, web
app, mobile app, landing page, form, or flow — this skill makes it default to the patterns users
already know, and call out where a design fights their mental models. It runs in two modes:

- **Design / build mode** — adopt the conventional pattern for each surface (navigation, forms,
  cart, auth, search…) as the default, and state which convention is being followed and why.
- **Review / audit mode** — compare an interface against expected conventions and return findings
  ranked **Critical → High → Medium → Low**, each naming the broken mental model, the likely user
  cost, and the conventional fix.

It also includes a four-gate framework for the harder question: *when is breaking a convention
actually justified?*

## Structure

```
jakobs-law-ux/
├── SKILL.md                      # core principle, the two modes, when-to-break rule
└── references/
    ├── conventions.md            # catalog of patterns users expect, by surface
    └── review-rubric.md          # audit method + deviation decision framework
```

- **`references/conventions.md`** — 11 surfaces (global chrome, navigation, buttons & affordances,
  forms, authentication, search, e‑commerce, icon meanings, feedback states, mobile, accessibility),
  each with *the convention / why users expect it / the common violation*.
- **`references/review-rubric.md`** — a 6‑step audit with a severity matrix and a finding template,
  plus a 4‑gate framework for justifying deviations (real benefit · core to differentiation ·
  instantly learnable · validated, not assumed).

## Install

Clone (or copy) the `jakobs-law-ux/` skill folder into your Claude Code skills directory:

**Personal (all projects):**
```bash
git clone https://github.com/P1tak4s/Jacobs-Law-UX.git
mkdir -p ~/.claude/skills
cp -R Jacobs-Law-UX ~/.claude/skills/jakobs-law-ux
```

**Project-scoped (one repo):**
```bash
mkdir -p .claude/skills
cp -R Jacobs-Law-UX .claude/skills/jakobs-law-ux
```

The skill folder must contain `SKILL.md` at its root.

## Usage

It triggers automatically when a request is about interface usability, or invoke it directly:

```
/jakobs-law-ux review the homepage
design a checkout flow — apply jakobs-law-ux
```

Examples:
- *"Review this landing page for usability."*
- *"Design a sign-up form."*
- *"Is this navigation intuitive? What would confuse a first-time user?"*
- *"I want a creative, unconventional menu — talk me through whether that's a good idea."*

## License

[MIT](LICENSE)
