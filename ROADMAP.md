# Roadmap

## Where this is going

A complete, original card roguelike in the browser whose every hand can be explained by an exact solver and whose balance is set by measurement, not guesswork.

## Constraints

- The workspace desktop has no internet and no sound. Art is vector graphics drawn in code.
- Original rules and content only. Poker hand rankings are common knowledge; charms, names and visuals are this project's own.
- About 4 CPU cores for the balance lab (worker threads).

## Phases

### 1. Cards and evaluation
- [ ] Card model with modified decks (added cards, removed ranks, wild cards)
- [ ] Hand evaluator for up to 8 cards; enumeration test over all 5-card hands
- [ ] Seeded generator and replayable runs

### 2. Scoring pipeline and charms
- [ ] Ordered pipeline: base values, per-card effects, retriggers, charm effects
- [ ] Charm scripting (triggers, conditions, counters) with a validator
- [ ] Exact big-number scores; loop guard for retriggers

### 3. The round
- [ ] Hands and discards left, target score, round end
- [ ] Rules test table (at least 100 cases)

### 4. Exact solver
- [ ] Brute-force reference for small positions
- [ ] Enumeration over draws with memoisation on the remaining-card multiset
- [ ] Bounds and pruning; objective: chance to reach the target, or expected score
- [ ] "Why" output: the best plays ranked with their numbers

### 5. Runs and the shop
- [ ] Shop, deck editing, card upgrades, run progression
- [ ] Run-level decisions by seeded rollouts using the solver

### 6. Balance lab
- [ ] Bot policies (greedy, solver-based, random)
- [ ] Millions of seeded runs on worker threads; win rate per charm and charm pair
- [ ] Fuzzing of every charm pair for crashes, non-termination and overflow

### 7. The game in Chrome
- [ ] Canvas or WebGL rendering, animations, original vector art
- [ ] Save and resume; the "why" panel; frame-time test

## Done means

- The evaluator classifies all 2,598,960 five-card hands into categories with exactly the known counts.
- The solver's best play and its value equal brute force on 10,000 random positions. A full position (8 cards in hand, 44 in the deck) is solved in under 100 ms in Node.
- The balance lab plays 1,000,000 seeded runs in under 10 minutes on the workspace desktop, and the same seed gives the same report.
- With at least 80 charms, fuzzing every pair of charms finishes with zero exceptions, zero runaway loops and exact scores.
- The game holds 60 fps in Chrome (frame time under 16.7 ms at the 95th percentile) during scoring animations.

## Open decisions

- Objective for the solver by default: chance to reach the target, or expected score.
- Hand size and the number of hands and discards per round.
- Big-number type: native BigInt, or a decimal representation for very large scores.
- How many charms to design before the first balance run.

## Later

- Daily seeded challenge with a shared leaderboard.
- Challenge decks with special rules.
