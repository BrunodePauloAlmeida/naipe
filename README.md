# Naipe

**A poker-hand roguelike deckbuilder with an exact solver. At any moment you can ask "what is the best play?", and a balance lab plays millions of seeded runs to tune the game.**

In Naipe ("suit", as in a deck of cards), you score points by playing poker hands from a deck you shape over a run. You add, remove and upgrade cards and collect charms that change how scoring works. Each round has a target score and a limited number of hands and discards. The rules, charms and art are original.

Games like this are easy to break by accident. One charm combined with another can make scores explode or loop forever, and it is hard to tell whether a hand was played well. Naipe's engine is built to answer both questions.

## The hard problem

1. **A rules engine with ordered effects.** Scoring is a pipeline. Each card and each charm adds, multiplies or retriggers in a defined order, and charms are data-driven scripts. Scores grow past 64-bit range, so the engine uses exact big-number arithmetic.
2. **Hand evaluation** for any subset of up to 8 held cards, including deck changes (extra cards, removed ranks, wild cards).
3. **The exact solver.** Given the hand, the remaining deck, the hands and discards left, and the charms, it finds:
   - the play or discard with the best chance of reaching the target;
   - or the best expected score.

   It works by exact enumeration over draws, with memoisation over the multiset of remaining cards and pruning by bounds.
4. **Run planning.** Shop and deck decisions over a whole run are judged with seeded Monte Carlo rollouts that use the solver inside each round.
5. **Balance lab.** It plays millions of seeded runs with several bot policies and reports win rates per charm and per pair of charms. It also finds combinations that overflow, never end, or win too often.
6. **The game in the browser.** Original vector art, animations, save and resume, and a "why" panel that shows the solver's reasoning for any hand.

## How it is checked

- The hand evaluator counts every 5-card hand from a standard deck and must match the known totals exactly.
- The solver is compared with brute force on thousands of random positions.
- The balance lab is reproducible from a seed.
- Every pair of charms is fuzzed for crashes and runaway loops.
- A frame-time test checks the browser game.

Exact targets are in [ROADMAP.md](ROADMAP.md).

## Data

All rules, charms and art are original. No art, names or text from other games.

## Rules this project follows

- No machine learning: exact search, enumeration and Monte Carlo rollouts with fixed policies.
- Every random draw comes from a seeded generator, so any run can be replayed.

## Status

Starting point only. See [ROADMAP.md](ROADMAP.md) and [docs/research.md](docs/research.md).

## Built with

TypeScript on Node 22 (engine, solver and balance lab in worker threads) and Chrome (game). Playwright runs the browser tests.

## Setup

```bash
npm test
```

## License

MIT. See [LICENSE](LICENSE).
