# SPIKE Quest

A timed class quiz game for LEGO® SPIKE™ Prime robotics lessons. Students join on tablets, style their own robot, answer questions about the hub, motors and sensors, word-block programming and gears, and play coding skill challenges along the way. The teacher screen shows a live leaderboard and topic mastery, and every game ends with a robot parade.

**Play:** https://jemuelsor.github.io/spikequest/
**Teacher screen:** https://jemuelsor.github.io/spikequest/#host

## What's new in v2.3.0

- **Pictures:** 49 of the 87 questions now have a diagram (hub, sensors, motors, word blocks, gears, wheels). The diagrams support the question without giving the answer away.
- **Clearer hints:** the cost is shown on the Hint button, there's a one-time tip for each player, and the removed answer **cracks**.
- **Skill challenge reward:** reach 150 coins in a challenge to earn a skill star, plus a free hint (or a streak shield on Hard).
- **Anti-spam:** tapping Next during the wait adds time. Block Builder has decoy blocks, and Block Builder and Bug Hunt freeze for a moment after a wrong tap, with bigger costs for repeated wrong taps.
- **Fits the screen:** the teacher screen fits 1280×720 to 1920×1080 projectors with a full class, and questions with pictures fit on tablets in both orientations.

### Also in v2.2.0
- Hints depend on difficulty: Easy 25 points, Normal and Mixed 50, Hard has no hints.
- New teacher screen with big join-code tiles and a live class stats strip.

### Also in v2.1.0
- Difficulty setting: Easy, Normal, Hard or Mixed
- Timed games (3–15 min) with topic choice and 87 SPIKE Prime questions
- My questions: paste your own set of 20+ questions
- Robot creator: bodies, faces, hats, capes, wings and backgrounds
- Teacher tools: pause, +1 min, rename or remove players, topic mastery bars
- New game-show look and logo

[Full changelog](CHANGELOG.md)

## Running a class game
1. On the classroom computer, open the **teacher screen** link above.
2. Choose the **game mode** (everyone for themselves, or team mode), the **game length**, the **questions** (SPIKE questions with chosen topics, or My questions) and the **difficulty** (Easy, Normal, Hard or Mixed).
3. Students **scan the QR code** on the screen, or open the play link and type the 5-letter code.
4. Students type their name and style their robot. They appear in the lobby when they're ready.
5. Press **Start game**. While it runs, you can **pause**, **add 1 minute** or **end the game**.
6. When time is up, every tablet shows its results and the teacher screen shows the parade, the rankings and what to practise.

**Teacher controls:** tap any player in the lobby or on the leaderboard to rename or remove them.

**Hidden shortcut:** hold the logo for 1.5 seconds on a student screen to open the teacher screen.

## Playing alone
On the join screen, tap **Play by myself**, then pick topics, 3, 5 or 10 minutes, and a difficulty. This is good for early finishers or home practice.

## My questions
Use your own questions for a lesson without touching the built-in ones.

1. In the teacher lobby, tap **Edit my questions**.
2. Paste one question per line:
   ```
   Question | Right answer | Wrong 1 | Wrong 2 | Wrong 3 | Explanation | Level
   ```
   Explanation and level (1, 2 or 3) are optional. You can also paste rows straight from Google Sheets or Excel, one column per part.
3. You need **at least 20** questions (maximum 100). The page shows any lines that need fixing.
4. Choose **My questions** in the lobby before starting.

Questions are saved on the computer you typed them on. Tablets receive them automatically when the game starts.

## How scoring works
| | Points |
|---|---|
| Level 1 / 2 / 3 question | 100 / 150 / 200 |
| Streak bonus | +10 for 2 in a row, up to +50 |
| Hint (removes a wrong answer) | Easy −25 · Normal/Mixed −50 · Hard: no hints. A correct answer always still scores |
| Skill challenge | up to 150. Reaching 150 earns a skill star and a free hint (streak shield on Hard) |
| Block Builder / Bug Hunt wrong tap | −5, then −10, then −15 in a row |

After a wrong answer, Next stays locked for 3 seconds (5 seconds after 3 wrong in a row), so guessing fast doesn't pay. The first early tap shows a warning, and each tap after that adds 1 second (up to 5 extra seconds).

## Good to know
- **Internet and Wi-Fi:** tablets connect to the teacher screen peer-to-peer using the free PeerJS service, and the QR code comes from a free online library. Some school networks block peer-to-peer connections, so test with one tablet before your first class.
- **Refreshing is safe:** if a tablet or the teacher screen reloads, the game picks up where it left off.
- **Saved on each tablet:** robot looks are saved per student name on each tablet. Nothing is sent anywhere else.
- **Sound:** each tablet has its own Sound button. iPads in silent mode may stay quiet.

## Kits
Quest is built so more LEGO kits can be added. All SPIKE Prime content sits in one `KITS` block at the top of the code in `index.html`. A WeDo kit can be added later and opened with `?kit=wedo`. Students keep their robot across kits.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole game (one file) |
| `CHANGELOG.md` | Full version history |

## Updating
1. Upload the new `index.html` (and any changed files) with **Add file → Upload files**.
2. Add a new section at the top of `CHANGELOG.md`, and update `version` in the `KITS` block.
3. Create a matching release under **Releases → Draft a new release**, for example `v2.3.0`.

---
Made for School of Robotics classes. LEGO® and SPIKE™ are trademarks of the LEGO Group, which does not sponsor or endorse this project.
