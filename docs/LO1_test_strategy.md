# LO1: Requirements and test strategy
 
This supports section 1 of the portfolio. It sorts the 57 requirements in `REQUIREMENTS.md` by kind and by level, says how I test each group, and says where each choice is weak. Numbers like 3.5 are requirement numbers from `REQUIREMENTS.md`.
 
## 1. Range of requirements (portfolio 1.1)
 
| Kind | Count | Which | What "passing" means |
|---|---|---|---|
| Functional | 49 | Everything not listed below | The behaviour is right or it is not |
| Measurable quality | 4 | 6.5, 7.5, 7.6, 8.5 | A number meets a stated threshold |
| Qualitative | 4 | 6.6, 7.8, 8.7, 8.8 | Judged by review, not by a test result |
 
The requirements also cover several different concerns:
 
- **Correctness of the rules:** dealing, betting, pots and hand ranking (groups 1 to 5).
- **Performance:** the equity estimate must finish within 1 second at the in-game setting (7.6).
- **Statistical accuracy:** the estimate must be within 2 percentage points of the exact value (7.5).
- **Robustness:** bad input never crashes the game or changes its state (3.8, 7.4, 8.1, 8.4).
- **Information hiding:** a bot never gets another player's cards, and the display never shows them before showdown (6.2, 8.6). This is the nearest the game has to a security requirement.
- **Reproducibility:** the same seed and inputs give the same game (8.5).
- **Maintainability and usability:** separate modules, configurable bots, readable output (6.6, 8.7, 8.8).
## 2. Levels of requirements (portfolio 1.2)
 
| Level | Count | Which | Example |
|---|---|---|---|
| Unit: one module alone | 29 | 1.1 to 1.4; 2.1; 3.1 to 3.6; 4.1 to 4.3; 5.1 to 5.5; 6.3 to 6.6; 7.1, 7.2, 7.4 to 7.6; 8.8 | 5.4: the ace is low only in A-2-3-4-5 |
| Integration: modules together | 19 | 2.2 to 2.8; 3.7 to 3.10; 4.4, 4.5; 6.1, 6.2; 7.3, 7.7; 8.3, 8.4 | 4.4: the engine gives each side pot (`pot.py`) to the best eligible hand (`evaluator.py`) |
| System: the whole game | 9 | 2.9, 2.10; 4.6; 7.8; 8.1, 8.2, 8.5 to 8.7 | 2.10: a full bot-only tournament ends with one winner |
 
The split follows the code. The small modules (`card`, `deck`, `player`, `pot`, `betting`, `evaluator`, `probability`) know nothing about the game engine, so they can be tested alone. `game.py` joins them, so anything about turn order, hand stages or payout is an integration requirement. Anything that needs `main.py`, typed commands or many hands in a row is a system requirement.
 
A few properties show up at more than one level on purpose. Chip handling is checked at unit level (4.1: the pot equals the contributions), at integration level (8.3: no balance goes negative after any action) and at system level (4.6: the table still holds 9,000 chips after every hand). If a fault gets past one level, the next one should catch it.
 
## 3. Test approach for each group (portfolio 1.3)
 
| Group | Main approach | Why |
|---|---|---|
| 1. Cards and deck | Example-based unit tests, including checks that a shuffle keeps all 52 cards unchanged and that a draw never repeats a card | The module is tiny and its rules are counts and uniqueness, which are exact |
| 2. Hand flow | State-based tests: drive `PokerGame` through each stage and check the allowed next stage. Scripted hands for fold-out, all-in run-out and heads-up. One seeded bot-only tournament | The engine is a state machine (`GameState`), so the natural test is of states and transitions |
| 3. Betting and blinds | Equivalence partitioning of each action into legal and illegal classes. Boundary values at the edges (minimum raise minus 1, the minimum, the maximum, the maximum plus 1; a call with exactly enough chips; blinds at a level change) | Betting rules are numeric ranges, and faults in range rules sit at the edges |
| 4. Pots and payout | Side-pot scenarios worked out by hand (two, three and four all-in amounts, with and without folded money). A check that pots plus refunds always equal the money put in | Side pots have a few tricky shapes that need exact expected answers, plus one conservation rule that must hold for every input |
| 5. Hand evaluation | One hand-written example per category and per tie-break rule. A comparison of the fast evaluator with the brute-force one on random 5 to 7 card sets (5.5) | The input space is about 134 million seven-card hands, far too many for examples. The code already has a second implementation to compare against |
| 6. Bots | Call `Bot.decide` directly on many generated situations and check the action is legal (6.1). Inspect what `get_bot_situation` hands over (6.2). Count bets and raises over 2,000 fixed situations per style (6.5) | Bot choices are random, so single examples prove little. Legality has to hold for every situation, and differences in style only show up in frequencies |
| 7. Probability estimate | Unit tests for the sum, the ranges and rejected input. An accuracy test against exact answers found by enumerating every outcome on the turn and river. Timed runs for 7.6. A state snapshot before and after for 7.7 | The estimate is random, so it needs a known right answer and a tolerance, not one exact expected value |
| 8. Robustness and state | Scripted keyboard input fed to `main.py` with the output captured (8.1, 8.2, 8.6). Invariant checks after every action of full seeded games (8.3). Two runs with one seed compared line by line (8.5). Review for 8.7 and 8.8 | These are properties of the whole program, so they are tested from outside or across whole games |
 
Techniques used across the plan: example-based unit testing, equivalence partitioning, boundary-value analysis, state-based testing, integration testing, system testing with scripted input, seeded random checks, comparison against a reference implementation, statistical testing with a tolerance, timing, and review.
 
Three of these do most of the work on the hard requirements:
 
- **Reference comparison (5.5).** `evaluate_bruteforce` tries all 21 five-card choices and is simple enough to trust. `evaluate` is fast but intricate. I feed 600 random hands to both, and any disagreement is a fault.
- **Checking a relation when the exact answer is not known.** The pot can never pay out more than was put in, so a seeded run of 25 hands with all-in bots checks that chips are conserved. I did not write other relation checks, such as swapping suits or adding an opponent, and they would be a good next step.
- **A tolerance based on the statistics (7.5).** With 10,000 simulations the standard error of the win probability is at most 0.5 percentage points, so the 2-point tolerance is four standard errors. A correct estimator would fail by chance fewer than once in 10,000 runs, and with a fixed seed never.
## 4. How appropriate the approach is (portfolio 1.4)
 
### Where it is strong
 
- Every requirement has at least one planned test or, for the four qualitative ones, a planned review.
- The riskiest code gets the strongest technique. Side pots, minimum raises and heads-up order are where this kind of game usually goes wrong, so they get boundary values and hand-worked scenarios, not just a happy-path test.
- Random behaviour is controlled, not ignored. Tests pass their own seeded random generator, so a failure can be replayed.
### Where it is weak
 
| Weakness | Effect | What I did about it |
|---|---|---|
| The reference evaluator is not fully independent: `evaluate_bruteforce` and the five-card path of `evaluate` both call `evaluate_five` | A fault in `evaluate_five` would be shared, and the comparison would still pass | Five-card hands are checked with hand-written examples for every category and tie-break (5.1, 5.3, 5.4) |
| Exact equity is only enumerated on the turn and river, and only heads-up | Pre-flop and multi-opponent accuracy is not checked against a true value | Accepted. With several opponents I only check that win, tie and loss sum to 1 |
| The timing test (7.6) depends on the machine | It could fail on a slow runner with no real fault | The limits are about four to five times the measured time, and the measured time is reported as well as pass or fail. The test passed on the CI runner |
| `bot_turn` in `main.py` quietly swaps an illegal bot action for a safe one | A full game would hide a bot that breaks 6.1 | 6.1 is tested by calling `Bot.decide` directly, not through `main.py` |
| 6.2 is tested by inspecting the data passed to the bot | Python cannot stop code from reaching other objects, so this shows the interface is clean, not that leaking is impossible | Accepted, and noted as a limit |
| 6.5 measures how often bots bet, not how well they play | A bot could be legal and different from the others and still play badly | Accepted: quality of play is not a requirement |
| State-based tests cover each stage change, not every sequence of actions | A fault that needs a rare sequence of raises and all-ins could be missed | The seeded full games with invariant checks run many sequences nobody wrote by hand |
| 8.7 (clear output) and 8.8 (separation) are judged by review | The result depends on the reviewer | The LO5 review uses a checklist so the judgement can be repeated |
| Tests are written after the existing code | They may follow what the code does instead of what the rules say | I worked out expected results from the requirement and the rules of poker before running anything. New code (instrumentation) was written test-first |
 
### Deliberately left out
 
- **Shuffle fairness.** The game uses Python's own `random.shuffle`, and testing the standard library's randomness seemed unnecessary. Test 1.3 only checks that a shuffle keeps the same 52 cards.
- **Security testing.** The game runs locally with no network, files or accounts, so there is nothing to attack beyond the information hiding already covered by 6.2 and 8.6.
- **Load and stress testing.** There is one user and no concurrency. The only heavy calculation is the equity estimate, which 7.6 covers.
- **Usability testing with real users, and testing on Windows.** Not done. CI runs on Linux (Ubuntu) and I develop on macOS.
Each of these would be a real gap for other software, an online poker site for example. Leaving them out is only reasonable because of what this program is.