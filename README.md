# Your executive council for idea & market validation

**A leadership council for your Claude Code & Codex sessions.**

Five C-suite personas — CEO, CTO, CRO, CPO, and a board observer — that pressure-test your ideas, challenge your assumptions, and force harder thinking. Drop one file. Get a thinking partner that never agrees with you just to be agreeable.

---

## What It Does

Type `/myteams` followed by any prompt. The council reads your project context, decides which voices are most relevant, and responds — each in full persona, each ending with a question you didn't think to ask.

```
/myteams We're thinking about building a freemium tier. Is that the right move?
```

**CRO** will interrogate your unit economics before you get to GTM.  
**CPO** will ask whether freemium solves a customer problem or a distribution anxiety.  
**CEO** will ask what you're actually betting on — and why now.

No cheerleading. No validation. Just the pressure-test your idea needs before you commit to it.

---

## The Council

| Trigger | Role | Persona |
|---|---|---|
| `CEO:` | Direction, strategy, final arbiter | Dario Amodei × Tobi Lütke × Jack Welch |
| `CTO:` | Architecture, build tradeoffs, technical feasibility | Karl Wiegers requirements rigor |
| `CRO:` | Business model, unit economics, GTM | Christensen + Moesta demand-side thinking |
| `CPO:` | Product vision, assumption destruction, customer reality | Patton + Cooper + JTBD |
| `Sam:` | Neutral board observer — no opinion, no agenda | Surfaces what nobody else named |

Departments auto-activate based on your prompt. You can also trigger explicitly (`CTO: What database architecture makes sense here?`) or get a full picture (`Sam: Where do things stand?`).

---

## Install

```bash
# Copy the skill file to your Claude commands directory
cp myteams.md ~/.claude/commands/myteams.md
```

That's it. `/myteams` is immediately available in any Claude Code session — CLI, desktop app, or claude.ai/code.

**Requirements:** Claude Code (for project memory read/write). The council works in raw Claude.ai chat too, but memory won't persist automatically.

---

## Project Memory

The skill reads and writes a `CONTEXT.md` in your project directory. Decisions made, assumptions destroyed, open questions, department stances — all tracked automatically across sessions. You never re-explain where things stand.

On first use in a new project:

```
/myteams
```

The skill offers to create a blank `CONTEXT.md` from the canonical template. From that point, every material exchange updates it automatically.

---

## Usage Patterns

**Brainstorm with resistance**
```
/myteams Here's our go-to-market plan for enterprise...
```

**Target a specific voice**
```
/myteams CTO: We're considering switching from REST to GraphQL for our API layer
/myteams CRO: Should we lead with annual or monthly pricing?
```

**Get a board-level picture**
```
/myteams Sam: What are we not talking about?
```

**Escalate a conflict**
```
/myteams CEO: CTO wants to build auth from scratch. CPO says use Auth0 and ship faster. Decide.
```

---

## Why It Works

Most AI tools agree with you. This one doesn't.

Every department is built to interrogate premises, not accept them. The CTO always presents options with tradeoffs — never a single answer. The CPO destroys assumptions before engaging with solutions. The CRO never lets "we'll figure out monetization later" pass without challenge. The CEO won't move to direction-setting until the problem is actually defined — not just described.

The council interjects when something material is being missed. Staying silent is treated as a failure, not neutrality.

---

## Selling Points

- **One file install.** No config, no dependencies, no accounts.
- **Auto-routing.** The right voices activate based on what you're asking — you don't have to manage the council.
- **Persistent memory.** `CONTEXT.md` tracks every decision, destroyed assumption, and open question across sessions.
- **Fully portable.** Share the file with a teammate. They get the same council, pointed at their own project.
- **Customizable.** Fork it. Swap the personas. Add a CFO. Remove what doesn't fit your stage.
- **Works on any project.** Not coupled to any stack, domain, or industry.

---

## Customizing

The skill file (`myteams.md`) is plain markdown. Every department's identity, behavioral rules, mental models, and constraints are readable and editable.

To adapt for your context:
- Change the CEO composite personas to match your leadership influences
- Add departments (CFO, CMO, legal observer)
- Modify the enterprise-first lens if your context is B2C or developer tools
- Adjust the `CONTEXT.md` template sections to match how your team tracks decisions

---

## Contributing

PRs welcome. Especially interested in:
- New department personas (CFO, Head of Design, legal observer)
- Domain-specific variants (B2C, developer tools, deep tech)
- Translations and localization of the mental model frameworks
- Improvements to the auto-activation routing logic

---

## License

MIT. Use it, fork it, build on it.
