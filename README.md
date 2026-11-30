# Texas Hold'em Poker (CLI)
 
A text-based Texas Hold'em tournament in Python. You play against eight computer opponents, each with a passive, balanced or aggressive style. It covers the full rules: blinds that rotate and rise, four betting rounds, side pots, split pots, hand evaluation and a showdown. On your turn you can ask for a Monte Carlo estimate of your chance of winning the hand.
 
The game only uses the Python standard library. You need `pytest` (and `pytest-cov` for coverage) only if you want to run the tests.
 
## Features
 
- **Nine players:** you and eight bots (`Player 2` to `Player 9`). Everyone starts with 1,000 chips.
- **Full hand flow:** pre-flop, flop, turn, river and showdown. The dealer, small blind and big blind move round after each hand.
- **Rising blinds:** they go up every 10 hands: 10/20, 15/30, 25/50, 50/100, 75/150, 100/200.
- **Betting rules:** fold, check, call, bet, raise and all-in, with minimum raises applied. An illegal action is rejected and the game state stays the same.
- **Pots:** side pots for players who are all-in for different amounts. When a pot is split, any odd chips go to the winners closest to the dealer's left.
- **Hand evaluator:** picks the best five of seven cards, from high card up to a royal flush, with kickers. The ace counts as low in A-2-3-4-5.
- **Bots:** pre-flop hands are scored with the Chen formula. After the flop, bots decide from their equity and the pot odds. The tuning settings are in `STRATEGY_SETTINGS` in `bot.py`.
- **Probability helper:** a Monte Carlo estimate of your win, tie and loss chances against the opponents still in the hand, plus some exact odds helpers based on outs.
- **Reproducible games:** pass `--seed` to get the same deals every time.
## Requirements
 
- Python 3.10 or newer (the tests run on 3.10 and 3.13)
- `pytest` and `pytest-cov`, only for the tests
## Getting started
 
```bash
git clone https://github.com/Random-Leg/Poker_Game.git
cd Poker_Game
 
# optional: a virtual environment for the tests
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install pytest pytest-cov
```
 
## Playing
 
```bash
python3 main.py              # start a game
python3 main.py --seed 42    # same deals every run
```
 
### Controls
 
| Input | Action |
|---|---|
| `f` / `fold` | Fold |
| `c` / `check` / `call` | Check if you can, otherwise call |
| `b 20` / `bet 20` | Bet 20 |
| `r 40` / `raise 40` | Raise by 40 **on top of** the current bet |
| `a` / `all-in` | Go all-in |
| `p` | Show your estimated win, tie and loss chances |
| `q` | Leave the table |
 
You get another hand after each one, until you are knocked out, you quit, or only one player has chips left.
 
## Running the tests
 
```bash
python -m pytest
```
 
There are 140 tests in `tests/`. Each of the eight requirement groups in `REQUIREMENTS.md` has its own test file, and there is one more file for the testing tools (`invariants.py` and `simulate.py`). `pytest.ini` puts the project root on the import path, so run the tests from the project root.
 
For branch coverage:
 
```bash
python -m pytest --cov --cov-branch --cov-report=term-missing
```
 
`./run_checks.sh` runs what the CI pipeline runs: the tests with coverage (it fails below 70%), then 20 seeded bot-only tournaments with the chip and card checks switched on. GitHub Actions does the same on Python 3.10 and 3.13 for every push and pull request.
 
## Project structure
 
```
.
├── main.py              # CLI entry point: table setup, game loop, output
├── game.py              # PokerGame engine: hand states, blinds, dealing, showdown
├── betting.py           # BettingRound: legal actions, minimum raise, round completion
├── pot.py               # Pot: player contributions, main and side pots
├── evaluator.py         # Hand ranking and tie-breaks (best 5 of 7)
├── probability.py       # Monte Carlo equity and exact odds helpers
├── bot.py               # Bot strategies (passive / balanced / aggressive)
├── player.py            # Player state: chips, cards, bets, folded or all-in
├── card.py              # Card, Rank, Suit (unique IDs 0-51)
├── deck.py              # 52-card deck: shuffle and draw
├── invariants.py        # Checks chips and cards after every action
├── simulate.py          # Seeded bot-only tournaments
├── tournament_stats.py  # Reliability check: many seeded tournaments, failure-rate bounds
├── run_checks.sh        # Tests with coverage, then 20 tournaments
├── pytest.ini
├── .coveragerc
├── REQUIREMENTS.md      # The 57 requirements
├── docs/                # Supporting notes for the testing portfolio
    ├── LO1_test_strategy.md
    ├── LO2_test_plan.md
    ├── LO3_results.md
    ├── LO5_review.md
├── tests/               # The 140 tests
└── .github/workflows/   # CI pipeline (tests.yml)
```
 
## Configuration
 
The main settings are constants you can edit directly:
 
- `STARTING_CHIPS`, `HUMAN_NAME` and `BOT_STRATEGIES` (which style each bot seat uses) in `main.py`
- `DEFAULT_BLIND_LEVELS` in `game.py`, and the `hands_per_level` argument to `PokerGame` (default 10)
- `STRATEGY_SETTINGS` in `bot.py`, which sets how tight, aggressive or bluff-prone each style is
- The number of Monte Carlo simulations, set with `simulations` on `monte_carlo_equity` or `PokerGame.get_human_equity` (2,000 in the game)
## Probability assumptions
 
The win estimate treats your opponents' hole cards as random cards from the deck, leaving out the cards you can see. It does not use how the opponents have bet. It uses the same evaluator as the game, so it ranks hands the same way the showdown does.
 
## Requirements and testing notes
 
`REQUIREMENTS.md` lists the 57 requirements, in eight groups: cards and deck, hand flow, betting and blinds, pots and payout, hand evaluation, bots, probability, and robustness. The `docs/` folder has the notes behind the testing portfolio: the test strategy (`LO1_test_strategy.md`), the test plan (`LO2_test_plan.md`), the test results (`LO3_results.md`) and the code review (`LO5_review.md`).
 