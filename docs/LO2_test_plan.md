# LO2: Test plan
 
This plan says what I test, in what order, with which tools, how I judge the results, and what could go wrong. I expected it to change as I went, and the changes are listed at the end.
 
## 1. Context and scope
 
**Item under test:** a command-line Texas Hold'em tournament in Python, ten modules, about 3,300 lines, plus about 380 lines of testing tools I added (`invariants.py`, `simulate.py`, `tournament_stats.py`). One human plays against eight bots.
 
**To be tested:** all 57 requirements, in eight groups: cards and deck, hand flow, betting and blinds, pots and payout, hand evaluation, bots, probability estimate, and robustness and state integrity.
 
**Not to be tested:** shuffle fairness (I trust Python's library), security, load, behaviour on Windows, and how well the bots play.
 
## 2. Assumptions and constraints
 
- One person (me) is developer, test designer and tester.
- The game code existed before the tests, so tests for existing code are written after it. New code (the instrumentation) is written test-first.
- Changes to the game code must stay small.
- Tools: `pytest` to run tests, `coverage.py` (through `pytest-cov`) for branch coverage, and GitHub Actions for continuous integration. I planned to use `hypothesis` for property-based tests, but in the end those checks run as seeded loops with Python's `random`, which risk 4 below allowed for. I planned `mutmut` (mutation testing) but dropped it for lack of time.
## 3. Risks and what I do about them
 
1. **Tests copy what the code does instead of what the rules say** (the same person wrote both). *Control:* I work out every expected result by hand from the requirement or the rules of poker before running the test.
2. **Random behaviour makes tests fail only sometimes.** *Control:* every test that involves chance sets a fixed seed, and statistical tests use a tolerance of four standard errors.
3. **The timing test fails on a slow machine.** *Control:* limits are about four to five times the measured time, and the measured time is reported.
4. **A tool cannot be installed or does not work.** *Control:* property-style checks can fall back to seeded loops with Python's `random`, and mutation testing can fall back to a small set of hand-made faults.
5. **Testing finds many faults.** *Control:* faults are graded critical, severe, moderate or cosmetic. Critical and severe ones are fixed, and the rest are recorded.
6. **Instrumentation changes how the game behaves.** *Control:* I run the same seeded game before and after each instrumentation change and compare the output.
## 4. Test strategy
 
### Order of work
 
Modules are integrated **bottom-up**, following which module uses which:
 
1. `card`, `deck`, `player` (use nothing else)
2. `evaluator`, `pot`, `betting`
3. `probability`, `bot`
4. `game` (uses all of the above)
5. `main` (the whole program)
Bottom-up needs no stubs, because everything a module uses has already been tested. The tests themselves act as the drivers. Within each step the **critical modules** go first. `evaluator`, `pot` and `betting` decide who wins and how much, and they hold the trickiest rules (side pots, minimum raises, the ace-low straight). A module's unit tests are finished before it is used in integration tests, so a failing integration test points at the interaction and not at the module.
 
### Model of the hand
 
The engine is a finite state machine with seven states:
 
`NEW_HAND -> PRE_FLOP -> FLOP -> TURN -> RIVER -> SHOWDOWN -> HAND_COMPLETE -> NEW_HAND`
 
Each of the four betting states also has a transition straight to `HAND_COMPLETE` when all but one player fold. That makes 11 legal transitions. The integration tests cover every one of them and check that each illegal move (flop to river, say) is rejected. The model leaves out the betting inside each state, which has too many combinations to list. The betting unit tests and the full seeded games cover that.
 
### Scaffolding
 
- **Stacked deck:** a test replaces the shuffle so chosen cards are dealt in a chosen order. Any test about who wins needs this.
- **Scripted player:** typed input is replaced by a list of commands, and printed output is captured.
- **Fixed equity:** `Bot.decide` already accepts a win probability, so bot tests do not have to run the simulation.
- **Bot-only game:** nine bots play a whole tournament from a seed with no human (`simulate.py`). It drives the system tests and checks the invariants in `invariants.py` after every action.
### Test design rule
 
Each test names the requirement it checks in its first line. There is one test file per requirement group, eight in total, so the file list shows which groups are covered. The tests of the instrumentation check the tools, not a requirement, and have their own file.
 
### When a test fails
 
1. Decide whether the test or the code is wrong, using the requirement.
2. If the code is wrong, record the fault: what, where, how severe, and which kind of test found it.
3. Fix critical and severe faults. The failing test stays in as the regression test for that fault.
## 5. Pass and fail criteria
 
A requirement **passes** when all the tests naming it pass. Testing as a whole is **complete** when:
 
- every one of the 57 requirements has at least one passing test (or a finished review, for the four qualitative ones);
- no critical or severe fault is open;
- branch coverage is at least 80% for every module;
- 1,000 seeded bot-only tournaments finish with no failure (no invariant broken, no illegal bot action).
**Not done:** mutation testing (target: a mutation score of at least 80% for `evaluator`, `pot` and `betting`) was planned but dropped for lack of time. Without it, how well the tests detect faults is only checked by a small set of faults I put in by hand.
 
## 6. Order of activities
 
1. Instrumentation and scaffolding.
2. Unit tests for `card`, `deck`, `player`, then `evaluator`, `pot`, `betting`.
3. Unit tests for `probability` and `bot`.
4. Integration tests: hand flow, payout, state rules. Needs step 2.
5. System tests: scripted games and bot-only tournaments. Needs steps 1 and 4.
6. Coverage run and fault fixes. Needs steps 2 to 5. (Mutation runs skipped.)
7. Code review and continuous integration. This only needs some tests to exist, so it does not wait for step 6. The pipeline runs the tests with a 70% coverage gate, then 20 seeded tournaments, on Python 3.10 and 3.13.
8. Evaluation of the results.
## 7. Monitoring
 
After each step I check three numbers: how many of the 57 requirements have a passing test, branch coverage per module, and the number of open faults by severity.
 
## 8. Changes to this plan
 
- 12 Nov: first version.
- 19 Nov: instrumentation written (`invariants.py`, `simulate.py`), and the bot-only game scaffold now names them. No game module was edited.
- 19 Nov: coverage and mutation testing deferred for lack of time, and the completion criteria and monitoring cut down to match.
- 19 Nov: I put coverage back as a completion criterion. Only mutation testing dropped.
- 25 Nov: coverage target simplified to one figure, at least 80% for every module, in place of the per-module targets (95%, 90%, 85% and 80%) I set on 12 Nov. Those had been set by risk before any measurement, and one figure is easier to state and to check. I also added a reliability target: no failure in 1,000 seeded bot-only tournaments.
 