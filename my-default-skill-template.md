# Personal Default Skill Template (2026-05-24)

**Purpose**: Copy-paste starting point for every new skill. Incorporates modular design, recognition-over-recall, and ruthless concision lessons from real usage.

---

```yaml
---
name: kebab-case-name-here
description: One crisp sentence describing exactly what this skill does and the trigger phrases that activate it. No colons, no quotes, no angle brackets. Plain YAML scalar only.
---

# Title Case Name Here

## When to Use
- Exact trigger phrase one
- Exact trigger phrase two (include variations the user actually types)
- ...

## Core Instructions
Write in imperative form. Highest-signal content first. Keep the entire body under ~350 tokens when possible.

Reference external modules in `references/` for anything longer than a paragraph.

## References (optional but recommended for modularity)
- `references/core-something.md` — short description of what lives there
- `references/anti-patterns.md` — what this skill must never do

## Success Criteria
- Model reliably applies X behavior
- Token usage stays efficient
- User sees consistent, high-quality output without extra prompting

## Anti-patterns to Avoid
- Verbose prose that buries the actual instructions
- Self-referential fluff that doesn't earn its tokens
- Forgetting to make the highest-signal content the most salient
```

---

## Quick Rules (Memorize These)

**Frontmatter `description` field (non-negotiable):**
- Plain scalar only — no wrapping quotes
- Zero instances of `: ` (colon + space)
- Zero `<` or `>` characters
- One line preferred

**Body philosophy:**
- Recognition over recall (make the important thing impossible to miss)
- Modular by default (extract reusable pieces into `references/`)
- Ruthless editing (if it doesn't change behavior, cut it)
- Imperative voice ("Do X", not "This skill helps with X")

**File naming:**
- Skill directory: `kebab-case-name/`
- SKILL.md must live at the root of that directory
- References go in `references/` (never nest deeper)

---

**How to use this template:**
1. Copy everything above the `---` line into a new `SKILL.md`
2. Replace placeholders
3. Run `validate-skill.sh` after editing
4. If the core logic is long, immediately factor it into `references/core-*.md`

This template is deliberately tighter and more modular than the raw `init-skill.sh` default because real usage showed the default encourages bloat.