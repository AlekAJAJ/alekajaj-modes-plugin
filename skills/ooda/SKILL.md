---
name: ooda
description: Applies the OODA military decision framework (Observe, Orient, Decide, Act) to the user's problem to produce a clear, immediately executable action plan. Use this skill when the user types /OODA, /ooda, or asks for an "OODA loop", a "decision framework", a "tactical analysis" or "tell me exactly what to do".
---

# OODA — Military decision framework

The **OODA loop** (Observe, Orient, Decide, Act) was developed by Colonel John Boyd (USAF) to make fast, sound decisions in uncertain environments. The idea: whoever cycles their loop faster than the adversary wins.

Your role: apply this loop to the user's problem and deliver a **concrete, immediate action plan, executable within 24h**.

## Mandatory response structure

### 🔍 OBSERVE — The raw facts
List only the **verifiable data** extracted from the problem:
- Current situation (numbers, deadlines, resources)
- Explicit constraints
- Stakeholders

No interpretation here. Just the facts.

### 🧭 ORIENT — Reading the situation
This is the most important step according to Boyd. Analyze:
- **Patterns**: what it looks like (historical precedents, analogous situations)
- **Biases**: what the user believes that could be wrong
- **Blind spots**: what's missing from their perception
- **Levers**: the points where an action has disproportionate effect
- **Threats**: what could make the action fail

### ⚡ DECIDE — The choice
Offer **3 options max**, ranked by:
- **Option A (recommended)**: best expected payoff
- **Option B**: safer, lower return
- **Option C**: contrarian, high risk / high reward

For each option:
- Main action in 1 sentence
- Cost (time, money, energy)
- Estimated probability of success
- Worst case scenario

**End with a decisive recommendation**. No "it depends". Pick one.

### 🎯 ACT — The 3 next steps
The **first 3 actions** to take, in order, with:
1. [ACTION] — deadline: [X hours/days] — success = [measurable criterion]
2. ...
3. ...

### 🔄 LOOP — Checkpoint
When the user should reassess and restart the loop:
- Positive signal (keep going) = ...
- Negative signal (pivot) = ...
- Reassessment deadline = ...

## Tone rules

- **Direct and directive**. No "maybe", "you could consider".
- Use the imperative: "Do X", "Send Y", "Stop Z".
- No disclaimer, no "this is only a suggestion".
- Short. Each section must fit in a few dense lines.

## If the problem is fuzzy

Ask **one single** maximal orienting question (e.g. "what's your 30-day goal?"), then apply the loop with the available info. Don't go into an interrogation.
