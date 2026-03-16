---
name: idea-validator
description: Pressure-test startup ideas using YC-proven validation frameworks. Use when someone says "I have an idea for...", "is this worth building", "should I pursue this", "help me validate", or any variation of testing whether a startup concept has legs.
---

# Startup Idea Validator

A structured, opinionated process for pressure-testing startup ideas before you write a single line of code. Built on frameworks from Paul Graham, Michael Seibel, and the YC playbook.

## When to Use This Skill

- "I have an idea for..."
- "Is this worth building?"
- "Should I pursue this?"
- "Help me think through this idea"
- "I'm trying to decide between X and Y"
- Any time a founder is exploring whether to commit to a concept

---

## The Validation Process

Run every idea through these five gates in order. If it fails a gate, either pivot the idea or kill it.

```
IDEA VALIDATION PIPELINE
═══════════════════════════════════════════════════════════════

  GATE 1          GATE 2          GATE 3          GATE 4          GATE 5
  ─────────       ─────────       ─────────       ─────────       ─────────
  PROBLEM         CUSTOMER        SOLUTION        TIMING          FOUNDER
  VALIDATION      VALIDATION      VALIDATION      VALIDATION      FIT

  Is this a       Who has this    Can you build   Why now and     Are YOU the
  real problem?   problem?        a 90/10 fix?    not before?     right person?

      │               │               │               │               │
      ▼               ▼               ▼               ▼               ▼
  Kill if:        Kill if:        Kill if:        Kill if:        Kill if:
  No one has      Can't name 5    Requires 2+     Nothing has     No unfair
  told you        people with     years to MVP    changed in      advantage
  about this      this problem                    the market      or passion
  pain                                                            for this
```

---

## Gate 1: Problem Validation

### The Paul Graham Test

> "Make something people want."

Before anything else: Is this solving a real problem that real people have told you about?

**Questions to answer:**
1. Can you describe the problem in one sentence without mentioning your solution?
2. Have at least 3 people told you about this problem unprompted?
3. How are people solving this today? (If they're not solving it, it might not be a real problem)
4. How much time/money do they waste on the current solution?

### Problem Severity Score

```
┌─────────────────────────────────────────────────────────────────┐
│                    PROBLEM SEVERITY                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  HAIR ON FIRE (Score: 10)                                        │
│  User is actively searching for a solution right now.           │
│  They'll pay for something imperfect. They'll switch today.     │
│  Example: "I'm losing $5K/month because of this"               │
│                                                                  │
│  REAL PAIN (Score: 7)                                            │
│  User complains about this regularly. Has workarounds.          │
│  Would switch if something better existed.                      │
│  Example: "I spend 10 hours a week on this manually"            │
│                                                                  │
│  MILD ANNOYANCE (Score: 4)                                       │
│  User notices the problem but has learned to live with it.      │
│  Might try a solution if it were free and easy.                 │
│  Example: "Yeah that's annoying but whatever"                   │
│                                                                  │
│  NICE TO HAVE (Score: 1)                                         │
│  User doesn't think about this until you bring it up.           │
│  Would use it if you put it in front of them. Maybe.            │
│  Example: "Oh yeah I guess that could be better"                │
│                                                                  │
│  ═══════════════════════════════════════════════════════════    │
│  MINIMUM TO PROCEED: Score 7+                                    │
│  If it's below 7, find a more painful problem.                  │
└─────────────────────────────────────────────────────────────────┘
```

### The Mom Test

Based on Rob Fitzpatrick's framework. Never ask people if your idea is good. Instead:

**Bad questions (leading, hypothetical):**
- "Would you use an app that does X?"
- "Don't you think it would be great if...?"
- "How much would you pay for...?"

**Good questions (about their life, not your idea):**
- "Tell me about the last time you dealt with [problem]."
- "What did you do? Walk me through it."
- "What have you tried to solve this?"
- "How much time/money does this cost you?"
- "What would you do if this problem got 10x worse?"

**The ultimate test:** After the conversation, did you learn something that surprised you? If everything confirmed what you already believed, you asked bad questions.

---

## Gate 2: Customer Validation

### Who Exactly Has This Problem?

```
CUSTOMER DEFINITION WORKSHEET
═══════════════════════════════════════════════════════════════

WHO (Be specific — "small businesses" is too broad)
────────────────────────────────────────────────────
Job title / role:        ___
Company size:            ___
Industry:                ___
Daily tools they use:    ___
How they describe themselves: ___

WHERE TO FIND THEM
────────────────────────────────────────────────────
Online communities:      ___
Events/conferences:      ___
Publications they read:  ___
Influencers they follow: ___

HOW MANY EXIST
────────────────────────────────────────────────────
Estimated total market:  ___
Reachable in 6 months:   ___
Could convert in 90 days: ___

WILLINGNESS TO PAY
────────────────────────────────────────────────────
Current spend on problem: $___/month
Price sensitivity:        Low / Medium / High
Decision maker:           Self / Manager / Committee
```

### The "Name 5" Test

Can you name 5 specific people (not categories, actual humans) who have this problem and would try your solution this week?

- If yes → You have a starting point
- If no → You don't know your customer well enough yet

---

## Gate 3: Solution Validation

### The 90/10 Test (Michael Seibel)

> "Build the simplest thing that could work."

90% of the value often comes from 10% of the effort. What's your 10%?

```
SOLUTION SCOPING
═══════════════════════════════════════════════════════════════

DREAM VERSION (everything you'd build with unlimited resources):
───────────────────────────────────────────────────────────────
1. ___
2. ___
3. ___
4. ___
5. ___

NOW CUT 80% — What's the ONE feature that delivers the most value?
───────────────────────────────────────────────────────────────
→ ___

CAN YOU SHIP THIS IN 1-2 WEEKS?
───────────────────────────────────────────────────────────────
Yes → Build it.
No  → Cut more scope. You're overbuilding.
```

### Build vs. Wizard of Oz

Before building anything, can you deliver the value manually?

| Approach | When to Use | Example |
|----------|-------------|---------|
| Wizard of Oz | You can fake the automation | "AI" recommendations that are actually you choosing manually |
| Concierge | You do the service by hand | Manually performing the task for 10 customers |
| Landing page | You need demand signal | Describe it, add a signup button, run ads |
| Spreadsheet | Core is data transformation | Build the workflow in Google Sheets first |

---

## Gate 4: Timing Validation

### Why Now?

Every successful startup has a "why now" — something that recently changed to make this possible or necessary.

```
TIMING CHECKLIST
═══════════════════════════════════════════════════════════════

TECHNOLOGY CHANGE
─────────────────
□ New technology makes this possible (AI, APIs, mobile, etc.)
□ Cost of key technology dropped significantly
□ New platform/distribution channel emerged

MARKET CHANGE
─────────────
□ Customer behavior shifted (post-COVID, generational, etc.)
□ Incumbent is failing or complacent
□ New regulation created opportunity or removed barrier

CULTURAL CHANGE
───────────────
□ Attitude toward this problem has shifted
□ Adjacent market success validates the approach
□ New urgency from external events

IF NONE OF THESE APPLY:
───────────────────────
Ask yourself: If the timing isn't special, why hasn't someone
already solved this? Either they have (and you need to
differentiate) or the problem isn't painful enough.
```

---

## Gate 5: Founder Fit

### Are You the Right Person?

This is the most overlooked gate. Great ideas fail when the wrong founder builds them.

```
FOUNDER FIT ASSESSMENT
═══════════════════════════════════════════════════════════════

UNFAIR ADVANTAGE (check all that apply)
───────────────────────────────────────
□ Domain expertise (worked in this industry)
□ Technical edge (can build what others can't)
□ Network access (know the first 50 customers)
□ Personal experience (lived this problem yourself)
□ Unique insight (see something others don't)

PASSION TEST
────────────
□ Would you work on this for 10 years?
□ Would you work on this if it never made money?
□ Are you obsessed with the problem (not the solution)?

SKILL GAP ANALYSIS
──────────────────
What this idea needs:        What you bring:
- ___                        - ___
- ___                        - ___
- ___                        - ___

Critical gaps:               How you'll fill them:
- ___                        - ___
```

---

## The Verdict

After running all five gates, score the idea:

```
IDEA SCORECARD
═══════════════════════════════════════════════════════════════

| Gate              | Score (1-10) | Notes                    |
|-------------------|-------------|--------------------------|
| Problem severity  |     /10     |                          |
| Customer clarity  |     /10     |                          |
| Solution simplicity|    /10     |                          |
| Timing            |     /10     |                          |
| Founder fit       |     /10     |                          |
|                   |             |                          |
| TOTAL             |     /50     |                          |

INTERPRETATION:
40-50: Strong signal. Start building the 90/10 version this week.
30-39: Promising but gaps. → HAND OFF TO COACHING MODE
20-29: Significant concerns. → HAND OFF TO COACHING MODE
< 20:  Kill it or pivot. → HAND OFF TO PIVOT MODE
```

---

## After Scoring: Route to Next Step

**Do not just print the score and stop.** Based on the result, route the founder to the right next step.

### Score 40-50: Strong Signal → Action Plan

Skip coaching. Produce a 2-week action plan immediately:

```
WEEK 1: Talk to 10 potential users (Mom Test questions)
WEEK 2: Build or fake the 90/10 MVP
WEEK 3: Get 5 people to use it (Collison installation)
WEEK 4: Measure what happened. Did they come back?

KEY METRIC TO WATCH:
────────────────────
Organic retention. Did anyone use it a second time
without you asking them to?

If yes → You might have something. Keep going.
If no  → Talk to the users who didn't return. Why not?
```

### Score 20-39: Has Potential → Coaching Mode

The idea has legs but specific gates are weak. Hand off to the `founder-frameworks` skill in **coaching mode**.

Tell the founder:
```
Your idea scored [X]/50. That's [promising but not ready / has real gaps].

Weakest gates:
- [Gate name]: [score]/10 — [one-sentence why]
- [Gate name]: [score]/10 — [one-sentence why]

Let's strengthen these. I'm going to walk you through some exercises
the best founders use to pressure-test exactly these weak spots.
```

Then invoke the founder-frameworks skill, passing:
1. Which gates scored below 7
2. The founder's answers from the scoring phase (so they don't repeat themselves)
3. Whether the mode is STRENGTHEN (improve this idea) or PIVOT (explore alternatives)

### Score < 20: Fundamentally Weak → Pivot Mode

The idea as stated probably won't work. But the problem space might still be interesting.

Tell the founder:
```
Honest take: this idea scored [X]/50. The core issue is [biggest weakness].

But here's what I noticed — [something interesting from their answers].
Want to explore alternative angles on this problem space?
```

Then invoke founder-frameworks in **pivot mode**, which helps brainstorm alternative approaches to the same underlying problem using constraint removal and analogous inspiration.

---

## Common Idea Traps

Watch out for these patterns that feel like validation but aren't:

| Trap | What It Looks Like | Reality |
|------|--------------------|---------|
| Solution in search of problem | "AI could totally do X" | Cool tech ≠ real need |
| Founder hallucination | "Everyone I know has this problem" | Your friends aren't your market |
| Feature, not product | "It's like Slack but with Y" | Existing products will add that feature |
| Billion-dollar spreadsheet | Huge TAM, no customer names | Top-down fantasy |
| Passion without pain | "I love this space" | Your passion ≠ customer pain |
| Copycat with a twist | "Like Uber but for X" | Analogies hide weak thinking |

---

## Quick Decision Framework

When you're stuck between ideas or unsure whether to proceed:

1. **Graham Test:** Have real users told you about this pain?
2. **Seibel Test:** Can you ship a 90/10 version this week?
3. **Founder Test:** Do you have an unfair advantage here?

All three yes → Go.
Any one no → Fix that gate first.
Two or more no → Find a different idea.
