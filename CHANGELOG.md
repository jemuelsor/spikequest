# Changelog

All notable changes to Quest (SPIKE Quest) are listed here, newest first.

## v2.3.0 — 11 December 2026

### New
- **Question pictures:** 46 new diagrams, so 49 of the 87 questions now have one: the hub (smiley face, centre light, Bluetooth button, shaking, tilting), colour/distance/force sensors, motors, turn dials, word-block stacks, gear pairs and trains, worm and bevel gears, axle, pulleys, wheels, and top-down wheel diagrams. The diagrams never show the answer. For example, the light-matrix counting question has no picture.
- **Skill challenge reward:** reaching the 150-coin cap gives a **skill star** (shown on the teacher leaderboard and results) plus a **free hint** for the next question. On Hard it gives a **streak shield** instead (the next wrong answer keeps your streak).
- **Hint tip:** a one-time tip explains the hint the first time each student sees it.

### Changed
- **Hint button** shows its cost (for example "−25", or "FREE"), and gently pulses after 12 seconds on a question.
- **Removed answers crack:** a crack line, greyed tile and crack sound, for both the hint and the 50/50 power-up.
- **Wrong-answer wait:** Next shows a countdown ring. The first early tap gives a warning, and each tap after that adds 1 second (max +5 s).
- **Block Builder:** 1–2 decoy blocks per program. A wrong tap freezes the blocks for 1 second, and the cost grows (−5, −10, −15) for wrong taps in a row. A perfect program earns +30, one mistake +20, more +10.
- **Bug Hunt:** the same freeze and growing cost. A first-try fix earns +25, one mistake +15, more +10.
- **Teacher screen sizing:** compact settings rows, Start button at the top of the Players card, and a scrolling player grid. With more than 6 players, the leaderboard and results list switch to compact multi-column cards. Tested with 14 players at 1920×1080, 1366×768 and 1280×720.
- **Tablet sizing:** in landscape, a question with a picture puts the picture beside the answers. Answer tiles and text scale with screen height, and the hint label shortens on narrow screens.

### Fixed
- On Hard, the 50/50 power-up could still appear even though Hard has no hints.
- The power-up "You found…" message showed a giant icon.
- Removed unused styling from the old lobby.

## v2.2.0 — 11 December 2026

### Changed
- **Hints now depend on difficulty:**

  | Difficulty | Hint cost |
  |---|---|
  | Easy | 25 points |
  | Normal | 50 points |
  | Mixed | 50 points |
  | Hard | No hints |

  On Hard the hint button is replaced by a "No hints on Hard" label.
- **Teacher screen redesign** (looks better on a projector):
  - Lobby: a blue hero banner with large join-code tiles and the QR code, a "Game settings" card, and a "Players" card with robot tiles and a ready count.
  - During the game: a header showing difficulty, topics and code, a large clock, and a stats strip with players, questions answered and class accuracy.
  - Results: a gold winners banner with the same class stats above the parade.

## v2.1.0 — 11 December 2026

### New
- **Difficulty setting** for class games and solo play:

  | Difficulty | Question levels |
  |---|---|
  | Easy | Level 1 only |
  | Normal | Levels 1–2 |
  | Hard | Levels 2–3 |
  | Mixed | All levels (default) |

  The lobby shows how many questions match your topics. If there are fewer than 6, all levels are used so the game never runs out. Works with My questions too.
- The teacher screen shows the difficulty next to the join code during a game.

### Fixed
- In a My questions game, the teacher's "Tricky questions" list sometimes showed text from the SPIKE questions instead of your own.

## v2.0.1 — 11 December 2026

### Fixed
- Gear pictures now turn like real gears: both gears have the same size teeth, the teeth interlock instead of mirroring each other, and the speeds follow the tooth ratio (the small gear turns 3 times for every turn of the big gear).
- Gears spin correctly on iPad Safari as well as Chrome.
- The "Small (motor)" label is no longer hidden behind the big gear.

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
