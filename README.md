# dres-founder-toolkit

An opinionated, YC-flavored Claude Code plugin for early-stage founders. Pressure-test ideas, size markets, prioritize features, and think like PG, Chesky, Horowitz, and Seibel.

## What's inside

### Skills (auto-activate based on what you're doing)

| Skill | What it does | Try saying... |
|-------|-------------|---------------|
| **idea-validator** | Pressure-test startup ideas through 5 validation gates | "I have an idea for..." |
| **founder-frameworks** | PG, Horowitz, Seibel decision frameworks | "Should I pivot?" / "Is this the right focus?" |
| **product-strategy** | RICE/ICE prioritization, JTBD, PRD templates | "What should I build next?" |
| **market-intel** | TAM/SAM/SOM, competitive analysis, investor narratives | "How big is this market?" |
| **customer-obsession** | Chesky's 11-star framework, design thinking | "Why aren't users recommending us?" |
| **humanizer** | Remove AI writing patterns from text | "Make this sound human" |

### Agent

| Agent | What it does |
|-------|-------------|
| **product-advisor** | Opinionated consumer product thinking partner. Draws on Chesky, Baxley (Apple), Krieger (Instagram), Lutke (Shopify), and Rachitsky. Pushes back on weak ideas. |

## Install

### From GitHub

```bash
claude plugin add https://github.com/Andresem611/dres-claude-skills
```

### Local (for development)

```bash
git clone https://github.com/Andresem611/dres-claude-skills.git
claude --plugin-dir ./dres-claude-skills
```

## Philosophy

This toolkit is opinionated. It assumes:

- You're pre-idea or early-stage (< 100 users)
- You should be talking to users every week
- You should ship a 90/10 MVP before building anything polished
- Do things that don't scale until you know what to scale
- Speed of learning beats quality of first version
- If you can't name 5 people who have the problem, you don't have a startup

The frameworks come from Paul Graham, Ben Horowitz, Michael Seibel, Brian Chesky, and the broader YC ecosystem.

## Usage

Just talk to Claude naturally. The skills activate automatically based on context:

- "I have an idea for a marketplace that connects X and Y" → idea-validator kicks in
- "Help me figure out the TAM for this" → market-intel activates
- "What should I build first?" → product-strategy + founder-frameworks
- "Why aren't users sticking around?" → customer-obsession
- "Review this investor email" → humanizer

For deeper product thinking, the **product-advisor** agent engages automatically on product/design/marketplace questions.

## License

MIT

## Author

Built by [Andres Martinez](https://github.com/Andresem611).
