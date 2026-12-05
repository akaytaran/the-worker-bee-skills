# Building with Claude Code and Unity

## Set-up phase
- New Unity project with the render pipeline and input system you will keep. Version control from the first hour; large files tracked with LFS.
- A test assembly for edit-mode tests and one for play-mode tests.
- Text tables for every language you plan, even if only one is filled.
- A short project instruction file for Claude: folder layout, naming, the reality rule, how to run the tests, what never to change without asking.

## Each phase
1. Claude reads the design document sections the phase covers.
2. Claude writes `plans/phase-N.md`: goal, files, tasks. The person approves.
3. For each task: write the test, make it pass, commit with a clear message.
4. Build, play the new part, take screenshots, write down what was checked.
5. Update the design document if a decision changed during building.

## Suggested phase order for a job simulator
1. The room and the hands: walking, picking up, carrying, putting down.
2. The core job action from start to finish, once, ugly but working.
3. Selling: customers, money, the end of the day.
4. The first consequence system (reputation, reader trust, customer mood).
5. Saving and loading.
6. Levels and the first hire.
7. Events and the first dilemma.
8. Polish pass: sounds, motion, small feedback on every action.
9. Languages, settings, performance measurement.
10. Demo build and its ending.

## The automatic player
Write a test that runs the game's rules for many in-game days with simple choices (always the safe option, always the risky one, random) and prints the money and reputation curves. Run it after every balance change.
