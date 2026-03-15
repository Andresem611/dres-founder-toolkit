---
name: product-strategy
description: Structure product ideation using RICE/ICE prioritization, jobs-to-be-done frameworks, and PRD templates. Use when evaluating new features, planning roadmaps, or deciding what to build next.
---

# Product Strategy & Feature Brainstorming

Transform scattered product ideas into a prioritized, validated roadmap. This skill provides frameworks for generating, evaluating, and specifying features systematically.

## When to Use This Skill

- Brainstorming new feature ideas
- Prioritizing what to build next
- Creating PRDs for implementation
- Evaluating feature requests from users
- Planning quarterly roadmaps
- Deciding between competing priorities

---

## Jobs-to-Be-Done Framework

Before building features, understand the underlying job customers are trying to accomplish.

### The JTBD Statement Format

```
When [SITUATION],
I want to [MOTIVATION],
so I can [EXPECTED OUTCOME].
```

### Writing Good JTBD Statements

```
EXAMPLES
════════════════════════════════════════════════

JOB 1: Progress Visibility
─────────────────────────────
When a customer asks how things are going,
I want to provide specific, evidence-based updates,
so I can demonstrate my value and keep them engaged.

JOB 2: Schedule Management
─────────────────────────────
When a client cancels last-minute,
I want to quickly fill that slot,
so I can maintain my income and help another customer.

JOB 3: Customer Retention
─────────────────────────────
When a customer starts disengaging,
I want to identify what's causing the disconnect,
so I can adjust my approach before they churn.

JOB 4: Professional Growth
─────────────────────────────
When I hit a ceiling with my current customers,
I want to expand my reach efficiently,
so I can grow my business without burning out.
```

### Job Map: The Hiring Process

Customers "hire" products to do jobs. Map the full hiring journey:

```
JOB MAP TEMPLATE
═══════════════════════════════════════════════════════════════

1. DEFINE          2. LOCATE           3. PREPARE
   What needs         Gather            Organize info
   to be              relevant          into shareable
   done?              information       format
       │                  │                  │
       ▼                  ▼                  ▼
   ┌─────────┐       ┌─────────┐       ┌─────────┐
   │ Trigger │       │ Find    │       │ Format  │
   │ event   │  ───► │ data &  │  ───► │ for     │
   │ happens │       │ context │       │ action  │
   └─────────┘       └─────────┘       └─────────┘
       │                  │                  │
   PAIN: ?            PAIN: ?            PAIN: ?

4. EXECUTE          5. CONFIRM          6. MODIFY
   Take the           Verify it          Adjust based
   action             worked             on response
       │                  │                  │
       ▼                  ▼                  ▼
   ┌─────────┐       ┌─────────┐       ┌─────────┐
   │ Do the  │       │ Check   │       │ Handle  │
   │ thing   │  ───► │ result  │  ───► │ follow- │
   │         │       │         │       │ up      │
   └─────────┘       └─────────┘       └─────────┘
       │                  │                  │
   PAIN: ?            PAIN: ?            PAIN: ?

WHERE YOUR PRODUCT HELPS:
═════════════════════════
Map each step to where your product reduces pain.
```

---

## Feature Prioritization: RICE Framework

Score every feature idea on four dimensions:

### The Formula

```
RICE SCORE = (Reach × Impact × Confidence) / Effort
```

### Dimension Definitions

```
┌─────────────────────────────────────────────────────────────────┐
│                    RICE DIMENSIONS                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  REACH                                                           │
│  ─────                                                           │
│  How many users will this affect in a given time period?         │
│                                                                  │
│  Examples (per quarter):                                         │
│  • Affects all users: [your WAU count]                          │
│  • Affects power users: [subset]                                │
│  • Affects only new signups: [subset]                           │
│                                                                  │
│  IMPACT                                                          │
│  ──────                                                          │
│  How much will this move the needle for those users?             │
│                                                                  │
│  Scale:                                                          │
│  3 = Massive impact (changes how they work)                      │
│  2 = High impact (significant improvement)                       │
│  1 = Medium impact (noticeable improvement)                      │
│  0.5 = Low impact (minor improvement)                            │
│  0.25 = Minimal impact                                           │
│                                                                  │
│  CONFIDENCE                                                      │
│  ──────────                                                      │
│  How sure are you about your estimates?                          │
│                                                                  │
│  Scale:                                                          │
│  100% = High confidence (data-backed)                            │
│  80% = Medium confidence (some evidence)                         │
│  50% = Low confidence (gut feeling)                              │
│                                                                  │
│  EFFORT                                                          │
│  ──────                                                          │
│  How many person-months to ship this?                            │
│                                                                  │
│  Examples:                                                       │
│  0.5 = Half a month                                              │
│  1 = One month                                                   │
│  3 = One quarter                                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### RICE Scoring Template

| Feature | Reach | Impact | Confidence | Effort | RICE Score |
|---------|-------|--------|------------|--------|------------|
| Feature A | ? | ? | ? | ? | ? |
| Feature B | ? | ? | ? | ? | ? |
| Feature C | ? | ? | ? | ? | ? |

---

## ICE Framework (Faster Alternative)

When you need quick prioritization without detailed analysis:

### The Formula

```
ICE SCORE = (Impact + Confidence + Ease) / 3
```

### Dimension Definitions

| Dimension | Scale | Question |
|-----------|-------|----------|
| Impact | 1-10 | How much will this move our key metric? |
| Confidence | 1-10 | How sure am I this will work? |
| Ease | 1-10 | How easy is this to implement? |

### ICE vs RICE Decision Guide

| Use ICE When | Use RICE When |
|--------------|---------------|
| Quick prioritization needed | Strategic planning |
| Early-stage exploration | Roadmap commitments |
| Many ideas to filter | Stakeholder buy-in needed |
| Internal alignment | External communication |

---

## Opportunity Solution Tree

Map opportunities to solutions visually:

```
OPPORTUNITY SOLUTION TREE
═══════════════════════════════════════════════════════════════

                    OUTCOME
            "Increase user retention"
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
   OPPORTUNITY     OPPORTUNITY     OPPORTUNITY
   "Save time      "Improve        "Grow their
    on admin"       outcomes"       business"
        │               │               │
   ┌────┴────┐     ┌────┴────┐     ┌────┴────┐
   ▼         ▼     ▼         ▼     ▼         ▼
SOLUTION  SOLUTION SOLUTION SOLUTION SOLUTION SOLUTION
"Auto     "One-   "Smart   "Upsell "Refer-  "Market-
 reports"  click   suggest" prompts" rals"    place"
           sched"

SELECTION CRITERIA:
───────────────────
For each solution, ask:
• Does it address the opportunity directly?
• Can we build it in < 1 month?
• Do we have evidence users want this?
• Does it compound over time?
```

---

## Brainstorming Techniques

### 1. Constraint Removal

Remove constraints one at a time and imagine solutions:

```
CONSTRAINT REMOVAL EXERCISE
═══════════════════════════════════════════════════════════════

What would your product look like if...

NO TIME CONSTRAINT
──────────────────
"If users had unlimited time, what would they do?"
→ [identify manual tasks they'd do perfectly]

YOUR SOLUTION: Automate the time-consuming parts

NO SKILL CONSTRAINT
───────────────────
"If users were experts at everything?"
→ [identify where they need guidance]

YOUR SOLUTION: Provide expert-level assistance

NO TECHNOLOGY CONSTRAINT
────────────────────────
"If any technology existed?"
→ [identify the dream experience]

YOUR SOLUTION: Build toward this vision incrementally
```

### 2. Worst Possible Idea

Generate intentionally bad ideas, then invert:

| Worst Idea | Inversion | Feature Idea |
|------------|-----------|--------------|
| Make users wait forever for updates | Real-time visibility | Live dashboard |
| Require 10 clicks to do anything | Zero-click automation | Auto-trigger from context |
| Use incomprehensible jargon | Plain-language everything | AI translation layer |

### 3. Analogous Inspiration

What do adjacent industries do well?

```
ANALOGOUS INSPIRATION
═══════════════════════════════════════════════════════════════

FITNESS APPS (Peloton, Strava)
────────────────────────────────
• Social sharing of achievements
• Streaks and consistency tracking
• Leaderboards and challenges
→ Apply to: User engagement

HEALTHCARE (Patient portals)
────────────────────────────────
• Clear progress visualizations
• Appointment reminders
• Secure messaging
→ Apply to: Communication

FINTECH (Mint, YNAB)
────────────────────────────────
• Automatic categorization
• Insights from data
• Goal tracking
→ Apply to: Business health
```

---

## PRD Template

When a feature is prioritized, spec it properly:

```markdown
# PRD: [Feature Name]

## Overview
**Goal:** [One sentence describing the outcome]
**Owner:** [Who's responsible]
**Status:** Draft | In Review | Approved | In Development

## Problem Statement
[2-3 sentences describing the problem this solves]

### User Stories
- As a [user type], I want to [action], so that [benefit]
- As a [user type], I want to [action], so that [benefit]

## Success Metrics
| Metric | Current | Target | Timeframe |
|--------|---------|--------|-----------|
| [Metric 1] | X | Y | Z weeks |
| [Metric 2] | X | Y | Z weeks |

## Solution

### User Flow
1. User does X
2. System responds with Y
3. User completes Z

### Requirements
**Must Have (P0)**
- [ ] Requirement 1
- [ ] Requirement 2

**Should Have (P1)**
- [ ] Requirement 3
- [ ] Requirement 4

**Nice to Have (P2)**
- [ ] Requirement 5

### Out of Scope
- [What we're explicitly NOT building]

## Design
[Link to Figma/mockups]

## Technical Considerations
- [API requirements]
- [Data model changes]
- [Dependencies]

## Rollout Plan
1. Phase 1: [Scope]
2. Phase 2: [Scope]

## Open Questions
- [ ] Question 1
- [ ] Question 2
```

---

## Roadmap Planning

### The Now / Next / Later Framework

```
┌─────────────────────────────────────────────────────────────────┐
│                    ROADMAP: NOW / NEXT / LATER                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  NOW (Current quarter)                                           │
│  ═════════════════════                                           │
│  Committed work. High confidence.                                │
│                                                                  │
│  • Feature A (In progress - 60%)                                │
│  • Feature B (Starting next week)                               │
│  • Bug fix C (This sprint)                                      │
│                                                                  │
│  NEXT (Next quarter)                                             │
│  ══════════════════                                              │
│  Planned but not started. Medium confidence.                     │
│                                                                  │
│  • Feature D (Pending research)                                  │
│  • Feature E (Design in progress)                               │
│  • Initiative F (Scoping)                                       │
│                                                                  │
│  LATER (Future)                                                  │
│  ═════════════                                                   │
│  Ideas for the future. Low confidence.                           │
│                                                                  │
│  • Vision item G                                                 │
│  • Exploratory item H                                           │
│  • User request I                                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Roadmap Review Cadence

| Timeframe | Activity |
|-----------|----------|
| Weekly | Update % complete on NOW items |
| Bi-weekly | Re-prioritize NEXT based on learnings |
| Monthly | Review LATER, promote to NEXT |
| Quarterly | Full roadmap reset and re-prioritization |

---

## Feature Validation Checklist

Before building, validate:

### User Evidence
- [ ] 3+ users have explicitly requested this
- [ ] Observed behavior supports the need
- [ ] Willingness to pay/use is confirmed

### Strategic Fit
- [ ] Aligns with current company priorities
- [ ] Doesn't fragment the product vision
- [ ] Can be shipped in < 1 month (MVP)

### Technical Feasibility
- [ ] Core team can build this
- [ ] No major architectural changes required
- [ ] Dependencies are manageable

### Business Impact
- [ ] Clear metric it will move
- [ ] Measurement plan in place
- [ ] Worth the opportunity cost

---

## Quick Decision Matrix

For rapid feature decisions:

```
                     HIGH IMPACT
                         │
          BUILD          │         BUILD
          (if easy)      │         (definitely)
                         │
    LOW ─────────────────┼───────────────── HIGH
    CONFIDENCE           │               CONFIDENCE
                         │
          SKIP           │         TEST
          (or research)  │         (validate first)
                         │
                     LOW IMPACT
```

---

## Feature Backlog Template

Maintain a living backlog with this structure:

| ID | Feature | RICE Score | Status | Owner | Notes |
|----|---------|------------|--------|-------|-------|
| F001 | [Feature] | ? | Now / Next / Later | ? | ? |
| F002 | [Feature] | ? | Now / Next / Later | ? | ? |

Review weekly. Re-score monthly.
