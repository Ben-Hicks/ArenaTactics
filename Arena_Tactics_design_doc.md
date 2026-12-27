# Arena Strategy Game: Design Summary

> **Agreed** means you chose it or backed it. **Proposed** means I suggested it and you haven't confirmed it. **Open** needs more thought.

## Vision

### Agreed

- A competitive strategy game with the feel of WotLK-era WoW arenas.
- Like Pokemon double battles, with a small team and much deeper movesets.
- Real-time, rewarding good-enough decisions under pressure rather than perfect play or fast inputs.

## Design Pillars

*From the WotLK discussion.*

- Crowd control is the key resource, and damage cashes it in.
- Scarce, trackable cooldowns, and CC chains limited by diminishing returns.
- Matches flow through setup, forced cooldown, punish window and reset.
- Distinct classes with clear weaknesses, plus meaningful peels, cross-CC, dispels and mana pressure.

## Actions and Timing

### Agreed

- Everything unfolds slowly in real time.
- Queued actions execute once the current action, cooldown or stun ends.
- Idle characters act automatically, with short, class-dependent actions that may reflect what they just did (melee auto-attack, mage wand or simple spell, healer filler on the last healed target).

### Proposed

- One queued action per character.
- Kick, trinket, cancel cast and one defensive skip the queue.
- Manual input replaces filler at once; fillers can't be kicked and never hit CC'd targets.
- Starting pace of about 4.5 seconds per action, or one decision every 1.5 seconds with three characters.

## Casts, Interrupts and Feints

### Agreed Direction

- Feint is a modifier chosen with a cast, which auto-cancels halfway.
- Interrupts are instant, and a feint ignores the lockout.

### Proposed

- Casts of about 2 seconds, kickable only in the first half.
- Kicks resolve at the midpoint, so timing within the window doesn't matter. A feint wastes the kick.
- Stuns can stop a cast at any point.
- Feints cost the time spent, with limited charges if spammed.

## Positioning

### Agreed

- Two key states: **committed** (attached to a target) and **hiding in cover** (blocks targeting both ways).
- Baiting enemies away from their healer should be possible.

### Proposed

- Characters not in cover are in the open. You can only affect characters in the same place, checked when a cast finishes.
- Commitment is a one-way link. Committed characters follow their target and can let go at any time.
- Rooted characters can't follow, which breaks the link. Moving takes about a second and is visible.
- Cleave hits your target and anyone directly linked to you; Bladestorm hits the whole linked chain.
- One cover spot shared by both teams.
- Cover wears down with use to prevent stalling, and rare knockbacks or grips force characters out.

## Open Questions

- [ ] How should dragging a melee into cover work, with rules simple enough to need little teaching?
- [ ] Is commitment required for melee attacks, and how long do committing and swapping take?
- [ ] How do ranged characters and swap restrictions work in the open?
- [ ] Does the midpoint rule keep feints and interrupts interesting?
- [ ] What are the team size, classes and number of abilities per character (I suggested five or six)?
- [ ] How do CC durations, diminishing returns, trinkets and resources work in real time?
- [ ] How will players read all the casts, links and cooldowns at once?
- [ ] Live PvP, AI opponents or both?

## Suggested First Prototype

A rough digital 2v2 with boxes and cast bars, testing readability, pacing and whether kicks and feints stay interesting after about 10 matches.
