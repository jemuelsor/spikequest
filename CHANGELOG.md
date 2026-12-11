# Changelog

All notable changes to Quest (SPIKE Quest) are listed here, newest first.

## v2.0.0 — 11 December 2026

The big update: timed games, your own questions, a full robot creator, teacher controls and a new look.

### New
- **Timed games.** The teacher picks 3, 5, 10 or 15 minutes. Questions keep coming until time runs out. Solo players pick 3, 5 or 10 minutes.
- **Choose topics.** The teacher picks any mix of The Hub, Motors & sensors, Programming and Gears. Solo players get the same choice.
- **My questions.** Teachers paste their own question set (minimum 20, maximum 100) from a spreadsheet or as `Question | Right | Wrong | Wrong | Wrong | Explanation | Level`. They're saved on the teacher computer and never replace the built-in questions.
- **Question levels.** Every question is Level 1, 2 or 3, worth 100, 150 or 200 points.
- **87 SPIKE Prime questions**, up from 30. All are word-blocks only (no Python), with realistic wrong answers and a few joke answers on easy questions.
- **Hint button.** Removes one wrong answer. It costs 50 points from what you win, so a correct answer always still scores.
- **Streak bonus.** +10 for 2 in a row, up to +50.
- **3 coding skill challenges:** Block Builder (sequencing), Rover Route (path planning) and Bug Hunt (debugging), alongside the 3 arcade ones.
- **Robot creator** with 7 bodies, 7 faces, 7 bases, 28 colours (including gold, silver, rainbow and galaxy), 29 hats, 15 capes and wings, and 23 backgrounds. Each student's look is saved by name on the tablet.
- **Robot parade** at the end of every class game.
- **Topic mastery bars** on the teacher screen, showing live class accuracy per topic.
- **Works on GitHub Pages** with live multiplayer, a new join code every class and a QR code to join.

### Teacher tools
- Pause and resume the timer, add 1 minute, and end the game (with a confirmation step).
- Tap a player to rename or remove them.
- Version number shown on the teacher screen.

### Improved
- **New look:** cleaner game-show design, the Outfit font, richer answer colours, one matching icon set and slightly larger text throughout.
- **New logo:** a wordmark with a pixel "I", plus a matching browser tab icon.
- **Answer feedback:** ✓ on the right answer, ✕ on yours, and a points breakdown (level, streak, hint).
- **Results screen:** stars, correct answers, accuracy, coins and scores by topic.
- **Skill challenges:** minigames are now shown as skill challenges, such as "Skill challenge: Debugging", on tablets and on the teacher screen.
- **Survives a refresh:** tablets and the teacher screen pick up where they left off. Tablets reconnect by themselves.
- **Fairer play:**
  - Next is locked for 3 seconds after a wrong answer (5 seconds after 3 wrong in a row) to stop guess-spamming.
  - Skill challenges give a maximum of 150 coins.
- **Smoother and sharper:** canvas games draw at full tablet resolution, and fewer network messages are sent.
- **Softer sounds,** and the Sound button now mutes everything.

### Removed
- Read-aloud voice.
- The fixed 30-question round, replaced by timed games.

### Fixed
- The Space key stayed blocked after Rover Dash.
- Bolts could appear on top of each other in Bolt Tap.
- Confetti flickered when two celebrations happened close together.
- The "Big" label under the gear pictures was cut off.
- Turning sound off caused an error.

### Under the hood
- All SPIKE content (topics, questions, levels, jokes and coding-challenge blocks) now lives in one **kit** block at the top of the code. The rest is shared **Quest** code, ready for a WeDo kit (`?kit=wedo`) later.
- Removed leftover code from the old shop, voice, podium and fixed-round versions.

## v1.0.0

- First SPIKE Prime version, adapted from WeDo Quest: 30 questions, 3 arcade minigames, robot colours, class and team modes.
