---
name: founder-frameworks
description: Apply proven startup wisdom from Paul Graham, Ben Horowitz, and Michael Seibel to strategic decisions. Use when facing product pivots, fundraising decisions, team challenges, evaluating whether you're doing things that don't scale appropriately for your stage, or when idea-validator hands off weak gates for coaching.
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - WebSearch
  - WebFetch
  - AskUserQuestion
---

# Founder First Principles Framework

Apply battle-tested startup wisdom to your strategic decisions. This skill synthesizes frameworks from Paul Graham (Y Combinator), Ben Horowitz (a16z), and Michael Seibel (YC CEO) into actionable decision-making tools.

## When to Use This Skill

- Evaluating product direction or pivot decisions
- Deciding what to build next vs. what to defer
- Navigating fundraising strategy and investor conversations
- Handling team dynamics or co-founder challenges
- Determining if current tactics match your startup's stage
- Gut-checking whether you're building something people want

---

## Core Framework: The Founder Decision Matrix

Before making any major decision, run it through this matrix:

```
┌─────────────────────────────────────────────────────────────────┐
│                    FOUNDER DECISION MATRIX                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. DESIRABILITY          2. SCALABILITY          3. TIMING     │
│  ─────────────────        ───────────────         ──────────    │
│  Do users desperately     Can this eventually     Is this the   │
│  want this?               scale, even if we       right moment  │
│                           do it manually now?     to focus on   │
│  Evidence required:                               this?         │
│  - User pull (not push)   Don't worry about                     │
│  - Willingness to pay     scale until you have   Stage-         │
│  - Behavior change        something people        appropriate?  │
│                           want                                   │
│                                                                  │
│  2x2 DECISION:                                                   │
│  ┌───────────────┬───────────────┐                              │
│  │ URGENT +      │ URGENT +      │                              │
│  │ IMPORTANT     │ NOT IMPORTANT │                              │
│  │ → DO NOW      │ → DELEGATE    │                              │
│  ├───────────────┼───────────────┤                              │
│  │ NOT URGENT +  │ NOT URGENT +  │                              │
│  │ IMPORTANT     │ NOT IMPORTANT │                              │
│  │ → SCHEDULE    │ → ELIMINATE   │                              │
│  └───────────────┴───────────────┘                              │
└─────────────────────────────────────────────────────────────────┘
```

---

## Paul Graham: Do Things That Don't Scale

### The Core Insight

> "The most common unscalable thing founders have to do at the start is recruit users manually. Nearly all startups have to. You can't wait for users to come to you. You have to go out and get them."

### Application for Early-Stage Startups

At pre-seed with a handful of users, you should be doing MORE unscalable things:

**Scalable (Avoid Premature Optimization)**
- Building complex automated onboarding
- Creating self-serve everything
- Optimizing for thousands of users

**Unscalable (Do More of This)**
- Personal onboarding calls with every user
- Manual setup of user accounts and dashboards
- White-glove customer support
- Handwritten follow-ups after key actions
- Personal texts to check on feature usage

### The Collison Installation

Stripe founders would literally install their software on users' computers while they watched. For your startup:

- Offer to set up a user's entire workflow in the system
- Import their existing data manually
- Configure their first automated workflow personally
- Sit with them (video call) through their first key action

### Metrics for "Enough Scale"

Don't scale until you hit:
- 100+ weekly active users
- Clear pattern of what features get used
- Repeatable onboarding process (discovered through manual repetition)
- Word-of-mouth referrals happening naturally

---

## Ben Horowitz: Peacetime CEO vs. Wartime CEO

### Assess Your Current Mode

```
┌─────────────────────────────────────────────────────────────────┐
│                    PEACETIME vs WARTIME                          │
├────────────────────────────┬────────────────────────────────────┤
│      PEACETIME CEO         │        WARTIME CEO                 │
├────────────────────────────┼────────────────────────────────────┤
│ Expand market share        │ Fight for survival                 │
│ Build culture deliberately │ Win at all costs                   │
│ Delegate broadly           │ Make all critical decisions        │
│ Long-term planning         │ Rapid tactical response            │
│ Hire for growth            │ Hire for immediate needs           │
│ Focus on process           │ Focus on results                   │
│ Encourage debate           │ Demand alignment                   │
└────────────────────────────┴────────────────────────────────────┘

HOW TO ASSESS YOUR MODE:
┌─────────────────────────────────────────────────────────────────┐
│ You're in WARTIME if:                                            │
│ - Pre-seed or actively fundraising (survival mode)              │
│ - Limited runway (< 12 months)                                  │
│ - Need to prove product-market fit                              │
│ - Must show traction to investors                               │
│                                                                  │
│ Appropriate Behaviors:                                           │
│ - Focus on metrics that matter for fundraising                  │
│ - Ship fast, validate faster                                    │
│ - Personal involvement in all key decisions                     │
│ - Ruthless prioritization                                       │
└─────────────────────────────────────────────────────────────────┘
```

### The Hard Thing About Hard Things

Horowitz's key insight: There are no easy answers. Good CEOs make decisions with incomplete information.

**Decision Framework When You Don't Know:**

1. Gather what information you can quickly (hours, not days)
2. Make the decision
3. Commit fully to execution
4. Be willing to reverse if new evidence emerges
5. Don't second-guess—execute

**Common Hard Decisions at Early Stage:**

The hard decision isn't technical—it's focus. With limited resources:
- Do you optimize the core product or build new features?
- Do you serve existing users better or acquire new ones?
- Do you build for your primary persona or expand to secondary?

Answer: Ask existing users what would make them recommend your product to 5 colleagues. Do that.

---

## Michael Seibel: The 90/10 Solution

### Core Principle

> "Build the simplest thing that could work. Ship it. See if anyone cares. Then iterate."

90% of the value often comes from 10% of the effort. Find that 10%.

### The YC Framework

**Step 1: Identify the Core Value Proposition**
What's the ONE thing that makes users' lives dramatically better?

**Step 2: Build Only That First**
Before adding secondary features, gamification, or complex workflows—prove the core works.

Questions to validate:
- Do users actually use the core feature?
- Do they come back for it?
- Does this solve a measurable pain?

**Step 3: Talk to Users Weekly**

Seibel's rule: Talk to users every single week.

```
Weekly User Conversation Template:
─────────────────────────────────
1. What's the hardest part of your week? (Pain discovery)
2. How did you use [product] this week? (Behavior check)
3. What almost made you stop using it? (Churn signals)
4. Who else should be using this? (Referral readiness)
5. What's one thing you wish it did? (Feature validation)
```

### The Speed Principle

> "If you're not embarrassed by the first version of your product, you've launched too late."

**Implications:**
- Ship features before they're polished
- Get real feedback, not theoretical feedback
- Speed of learning > quality of first version

---

## Integrated Decision Tree

Use this tree for major strategic decisions:

```
                         START HERE
                              │
                              ▼
              ┌───────────────────────────────┐
              │ Is this solving a real pain   │
              │ that users have told you      │
              │ about directly?               │
              └───────────────────────────────┘
                    │               │
                   YES              NO
                    │               │
                    ▼               ▼
         ┌─────────────────┐   ┌─────────────────┐
         │ Can you ship a  │   │ STOP. Talk to   │
         │ 90/10 version   │   │ 5 users first.  │
         │ this week?      │   │ Validate pain.  │
         └─────────────────┘   └─────────────────┘
              │        │
             YES       NO
              │        │
              ▼        ▼
    ┌──────────────┐  ┌──────────────────────┐
    │ Ship it.     │  │ What's blocking you? │
    │ Get feedback.│  └──────────────────────┘
    │ Iterate.     │        │           │
    └──────────────┘    SCOPE        RESOURCES
                          │           │
                          ▼           ▼
                    ┌─────────┐  ┌─────────────┐
                    │ Cut     │  │ Is this     │
                    │ scope   │  │ critical    │
                    │ by 80%  │  │ path to     │
                    └─────────┘  │ revenue/    │
                                 │ fundraise?  │
                                 └─────────────┘
                                   │        │
                                  YES       NO
                                   │        │
                                   ▼        ▼
                            ┌─────────┐ ┌─────────┐
                            │ Find a  │ │ Defer.  │
                            │ way.    │ │ Focus.  │
                            └─────────┘ └─────────┘
```

---

## Key Quotes to Remember

**Paul Graham:**
- "Make something people want."
- "It's better to have 100 users who love you than 1 million who kind of like you."
- "Startups rarely die from competition. They die from suicide."

**Ben Horowitz:**
- "Take care of the people, the products, and the profits—in that order."
- "There are no silver bullets, only lead bullets."
- "The hard thing isn't setting a big, hairy, audacious goal. The hard thing is laying people off."

**Michael Seibel:**
- "Don't build products no one wants."
- "Launch something. See if anyone uses it."
- "Your job is to talk to users, not to talk to investors about talking to users."

---

## Stage Checklist

- [ ] Are we talking to users weekly? (Seibel test)
- [ ] What's our "Collison installation" moment?
- [ ] Have we identified the 90/10 feature?
- [ ] Are we in wartime or peacetime mode?
- [ ] What would make 100% of current users recommend us?

## Red Flags to Watch

1. **Building for scale at 10 users** - Premature optimization
2. **Not talking to users weekly** - Losing touch with reality
3. **Adding features instead of validating core** - Avoiding hard truth
4. **Peacetime behavior during wartime** - Misaligned leadership
5. **Months between ships** - Too slow to learn

---

## Using This Skill

### Standalone Mode

When facing a decision, ask:

1. **Graham Test:** Would I do this manually for every user if I had to?
2. **Horowitz Test:** Is this a wartime or peacetime decision?
3. **Seibel Test:** Can I ship a 90/10 version this week and learn?

If all three align → Execute with confidence.
If they conflict → Default to talking to users for clarity.

---

## Coaching Mode (Triggered by idea-validator)

When idea-validator hands off weak gates, this skill enters an interactive coaching session. Use AskUserQuestion for every question — this is a conversation, not a lecture.

### How Coaching Mode Works

1. Receive the weak gates and the founder's previous answers
2. For each weak gate (starting with the weakest), run the matching exercise
3. Ask real questions from the founders who invented these frameworks
4. After each gate exercise, assess: STRENGTHEN (the idea improved) or PIVOT (the idea is fundamentally flawed on this dimension — explore alternatives)
5. After all weak gates are coached, produce a 2-week action plan
6. Suggest re-running idea-validator after completing the actions

### Gate-to-Framework Mapping

```
WEAK GATE                → FRAMEWORK           → REAL QUESTIONS TO ASK
═══════════════════════════════════════════════════════════════════════

Problem severity < 7     → Mom Test +          → Fitzpatrick questions
                           Graham filter         + Graham filter

Customer clarity < 7     → Seibel specificity  → Seibel questions
                           + Name 5 test

Solution too complex     → Seibel 90/10        → Seibel + Graham
                           + Build vs Fake        questions

Timing unclear           → Why Now framework   → Graham + Horowitz
                                                  questions

Founder fit weak         → Unfair advantage    → Horowitz self-audit
                           audit                  questions
```

---

## The Question Bank

These are the actual questions these founders ask. Use them with AskUserQuestion during coaching.

### Problem Severity — Fitzpatrick + Graham Questions

When problem severity scores below 7, ask these **one at a time**:

1. **"Talk me through the last time you or someone you know dealt with this problem."**
   — Rob Fitzpatrick, The Mom Test. Forces specifics over hypotheticals.

2. **"What did they do about it? What else have they tried?"**
   — Fitzpatrick. If they haven't tried to solve it, they won't pay you to solve it either.

3. **"What are the implications of not solving this? What does it cost them?"**
   — Fitzpatrick. Separates "I'd pay to fix this" from "yeah it's annoying but whatever."

4. **"Who wants this so much that they'll use it even when it's a crappy version one made by a two-person startup they've never heard of?"**
   — Paul Graham, "How to Get Startup Ideas." The ultimate filter.

**After these questions, reassess:**
- If the founder can describe specific people with specific pain → problem is real, score improves
- If answers are vague or hypothetical → the problem might not be painful enough. Consider pivoting to an adjacent, more painful problem.

### Customer Clarity — Seibel Questions

When customer clarity scores below 7:

1. **"What does your company do? Explain it to me like I'm not in your industry. No jargon."**
   — Michael Seibel, YC interviews. If they can't explain it simply, they don't understand their customer.

2. **"Who specifically is your user? Give me a name, not a demographic."**
   — Seibel. He wants the actual person, not "small business owners aged 25-40."

3. **"What makes new users try you? And why do the reluctant ones hold back?"**
   — Seibel, YC interview question bank. Tests whether they understand their acquisition funnel.

4. **"What has surprised you about how people use this (or react to the idea)?"**
   — Seibel. Tests whether they're actually paying attention vs. running on assumptions.

**After these questions, reassess:**
- If they can name 5 specific people → customer is clear
- If they're describing demographics or personas → they need to go talk to real humans first

### Solution Complexity — Seibel + Graham Questions

When the solution is overbuilt or unclear:

1. **"What's the simplest version of this that could work? Now cut 80% of that."**
   — Derived from Seibel's 90/10 principle.

2. **"How big could this get if you did the right things? Not how big is it now — how big could it get?"**
   — Paul Graham, "Do Things That Don't Scale." Reframes from "is this impressive?" to "is this worth pursuing?"

3. **"Can you deliver this value by hand to 5 people this week, without writing any code?"**
   — Derived from Graham's Collison Installation and Wizard of Oz testing.

4. **"If you are not drowning in demand, you don't have product-market fit."**
   — Seibel. Frame as: "Are you drowning in demand for what you've described? If not, what's the simpler version people ARE pulling for?"

### Timing — Graham + Horowitz Questions

When timing scores below 7:

1. **"What recently changed that makes this possible now, that wasn't possible 2 years ago?"**
   — Derived from Graham's "Why Now" emphasis in YC applications.

2. **"Are you default alive or default dead?"**
   — Paul Graham, "Default Alive or Default Dead?" The most important question he asks at YC office hours. Meaning: at your current growth rate and burn, do you survive?

3. **"Am I in peacetime or wartime right now?"**
   — Ben Horowitz. Forces founders to correctly diagnose their situation before choosing strategy.

4. **"What are you going to do that [biggest incumbent] can't?"**
   — Graham, classic YC dinner-table question. If timing is right, the answer should be obvious.

### Founder Fit — Horowitz Self-Audit Questions

When founder fit scores below 7:

1. **"What am I not doing?"**
   — Ben Horowitz, The Hard Thing About Hard Things. His most important self-audit question.

2. **"What would I do if we went bankrupt tomorrow?"**
   — Horowitz. This is how he saved Loudcloud — reframing from "what's the worst?" to "what would I do if the worst happened?" The answer became a $1.6B exit.

3. **"Is there still a move on the board?"**
   — Horowitz. "There is always a move. You just have to find it." Tests whether the founder has stopped looking.

4. **"Why are YOU the right person for this, specifically? Not 'I'm passionate' — what's your unfair advantage?"**
   — Derived from Graham's emphasis on founder-market fit at YC.

---

## Pivot Mode

When the idea scores < 20, or when coaching reveals a fundamental flaw, switch to pivot mode.

**Don't abandon the problem space.** The founder was interested in this area for a reason. Use these techniques:

1. **Adjacent Problem:** "The problem you described isn't painful enough. But you mentioned [X] during our conversation — is THAT more painful?"

2. **Constraint Removal:** "What if the technology constraint didn't exist? What if you had unlimited engineering? What would the dream solution look like?" Then work backward to find the 90/10 version.

3. **Chesky's 11-Star Reframe:**
   — "What would a 5-star version of solving this problem look like?"
   — "What would a 7-star version look like?"
   — "What would a 10-star version look like?"
   — "What can you do, not to make this better, but to make users tell everyone about it?"
   — Brian Chesky, Masters of Scale. The sweet spot is between 7-9 stars.

4. **Inversion:** "What's the absolute worst way to solve this problem?" Then flip each bad idea.

After pivoting, re-run the idea-validator scorecard on the new angle.

---

## The 2-Week Action Plan

After coaching (strengthen or pivot), produce a concrete action plan. Every action must be **specific** — built from what the founder told you during the session.

```
YOUR 2-WEEK VALIDATION SPRINT
═══════════════════════════════

Based on our conversation, here's your plan:

WEEK 1: [WEAKEST GATE]
─────────────────────────────
□ [Specific action with specific person/community/channel]
□ [Specific action — e.g., "DM 5 people in [community they named]
   and ask: 'Talk me through the last time you dealt with [problem]'"]
□ [Specific action]

WEEK 2: [SECOND WEAKEST GATE]
─────────────────────────────
□ [Specific action]
□ [Specific action]
□ [Specific action]

AFTER COMPLETING:
─────────────────
Re-run the idea-validator to see if your scores improved.
Target: 35+/50 before writing any code.

BEFORE/AFTER:
| Gate              | Before | After (projected) |
|-------------------|--------|-------------------|
| Problem severity  |   /10  |       /10         |
| Customer clarity  |   /10  |       /10         |
| Solution simplicity|  /10  |       /10         |
| Timing            |   /10  |       /10         |
| Founder fit       |   /10  |       /10         |
| TOTAL             |   /50  |       /50         |
```

**Key rule:** Actions should be achievable by one person in the timeframe. No "build an MVP" in week 1 — that's a cop-out. Real actions are conversations, experiments, and research.
