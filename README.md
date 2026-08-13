# Backtester Engine

**A research-grade NIFTY options laboratory.**  
Turn raw Indian-market option history into a decision engine — not a toy chart, a full-cycle strategy autopsy.

This repo is where ideas get **killed or crowned** before a single rupee hits the tape. It backtests NIFTY call/put paths the way a desk would: instrument-level contracts, expiry-aware series, and a strategy loop you can mutate in minutes.

> *If you cannot explain why a trade won, you do not have an edge. You have a screenshot.*

---

## Why this exists

Retail backtests lie. They skip expiry physics, pretend fills are free, and report a Sharpe that would embarrass a coin flip.

This engine is built to answer the only questions that matter:

| Question | What the notebooks actually do |
|---|---|
| Did the edge survive real NIFTY option chains? | Replays **listed CE / PE contracts** (strikes + expiries), not a synthetic index fantasy |
| Is the signal a strategy or a lucky week? | Walks history through a dedicated **strategy-check** notebook |
| Can I iterate without rewriting a broker stack? | Built on the Python `backtesting` core, then specialised for index options |

---

## What's inside

```
backtester_engine/
├── up_bktster.ipynb     # Primary research cockpit — load chains, run the loop, inspect fills
└── strat_ckeck.ipynb    # Strategy interrogation — does the rule still hold when you change the lens?
```

**`up_bktster.ipynb`** is the war room. Historical NIFTY option series go in; trade-by-trade truth comes out.

**`strat_ckeck.ipynb`** is the lie detector. Same universe, different questions — so a curve-fit cannot hide behind a single plot.

---

## The claim

Most “algo” GitHubs are a Moving Average cross on Yahoo daily bars.

This is **index-options research infrastructure**:

- Contract-level NIFTY options (calls *and* puts, dated expiries)
- Notebook-native research velocity — change a rule, rerun, see the corpse
- Built to sit *upstream* of a live / paper execution stack (see [`paper_trading_engine`](https://github.com/vibhuvankrishna/paper_trading_engine) and [`buy_from_low`](https://github.com/vibhuvankrishna/buy_from_low))

Research here. Execute there. Never confuse the two.

---

## Quick start

```bash
git clone https://github.com/vibhuvankrishna/backtester_engine.git
cd backtester_engine
pip install jupyter pandas numpy matplotlib backtesting
jupyter notebook
```

Open `up_bktster.ipynb` first. Then torture the same idea in `strat_ckeck.ipynb`.

---

## How to read the results like an adult

A green equity curve is not a strategy. Demand:

1. **Path dependence** — did it only work in one vol regime?
2. **Expiry effects** — theta and strike drift will eat naive rules
3. **Fill honesty** — if the notebook assumes mid, live will not
4. **Kill criteria** — a strategy without a stop is a blog post

When a rule survives this notebook, it earns a ticket to the paper engine. Most will not. That is the point.

---

## Stack

| Layer | Choice |
|---|---|
| Research UI | Jupyter |
| Data / wrangling | pandas · numpy |
| Event loop | Python `backtesting` |
| Universe | NSE NIFTY index options |

---

## Author

**K. Vibhuvan Krishna** — building the full loop: *research → paper tape → live options execution*.

- GitHub: [vibhuvankrishna](https://github.com/vibhuvankrishna)

---

*This is research software. Past paths do not predict future prints. Do not trade size you cannot intellectually and financially survive.*
