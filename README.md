## Demo

https://github.com/user-attachments/assets/992c68b7-1be1-4ca1-b885-f707121d1cd6

# Math Dungeon

Turn-based dungeon math RPG for 5th graders. TypeScript throughout, drawn with [Konva](https://konvajs.org/) and built with Vite. The whole game runs in the browser: `index.html` at the repo root loads `src/main.ts`, and the screens in `src/` call the game logic in `backend/` directly. No server is needed.

```
npm install
npm run dev            # game in the browser on http://localhost:5173
npm test               # Vitest
npm run typecheck      # TypeScript errors across the whole project
npm run build          # production build into dist/
```

Adding `?potion` to the URL skips straight to the potion lab, for testing.

## Sprint 1 (main game only)

| Area | Owner | Files |
|---|---|---|
| Hints | Arushi | `backend/equations/hints/hint.ts`, `LongMultiplicationHint.ts`, `LongDivisionHint.ts`, `backend/equations/equationUtils.ts`, `frontend/src/hintPopUp/model/HintPopUpModel.ts`, `view/HintPopUpView.ts`, `controller/HintPopUpController.ts`, `tests/hints.test.ts` |
| Wrong Answer Explanations (worked solutions and Konva popup UI) | Darsh | Solutions: `backend/equations/wrongAnswerExplanation/wrongAnswerExplanation.ts`, `LongMultiplicationExplanation.ts`, `LongDivisionExplanation.ts`. Popup UI: `frontend/src/wrongAnswerExplanationPopUp/model/WrongAnswerPopUpModel.ts`, `view/WrongAnswerPopUpView.ts`, `controller/WrongAnswerPopUpController.ts`. Tests: `tests/explanations.test.ts` |
| Combat | David | `backend/game/Combat.ts`, `Monster.ts`, `BasicMonster.ts`, `src/screens/CombatMainScreen/CombatMainScreenController.ts`, `CombatMainScreenModel.ts`, `CombatMainScreenView.ts`, `src/screens/GameOverScreen/*`, `tests/combat.test.ts`, `tests/gameOverScreen.test.ts` |
| Rest | Lianshi | `backend/game/RestStop.ts`, `src/screens/RestScreen/*`, `tests/rest.test.ts` |
| Equations | Oliver | `backend/equations/RandomEquation.ts`, `MultiplicationEquation.ts`, `DivisionEquation.ts`, `MultiOperationEquation.ts`, `EquationFactory.ts`, `tests/equations.test.ts` |
| UI | Ryan | `index.html`, `src/main.ts`, `src/types.ts`, `src/constants.ts`, `src/screens/TitleScreen/*` |
| Level map + player | Sally | `backend/game/Level.ts`, `LevelNode.ts`, `GameManager.ts`, `Player.ts`, `src/screens/LevelMapScreen/*`, `tests/level.test.ts`, `tests/player.test.ts` |

Shared: `backend/game/GameState.ts`, `Health.ts`.

## Sprint 2 (rest minigames, potions, leaderboard)

Task checklists and estimates are in [SPRINT2.md](SPRINT2.md). UI for the new screens: Ryan, except the upgrade minigame (Darsh).

| Story | Owner | Files |
|---|---|---|
| Use potions in battle | Arushi | `src/screens/CombatMainScreen/PotionPopUpView.ts`, `CombatMainScreenController.ts`, `CombatMainScreenView.ts`, `usePotion()` in `backend/game/Combat.ts`, `tests/potionCombat.test.ts` |
| Leaderboard | Darsh | `backend/game/Leaderboard/FloorLeaderboard.ts`, `src/GameSession.ts` (records each finished game), `src/screens/LeaderboardScreen/*`, `tests/leaderboard.test.ts` |
| Upgrade minigame (60 s times tables, one upgrade per level) | Darsh (frontend), David (backend) | Darsh: `src/screens/UpgradeMinigameScreen/*`, `tests/upgradeScreen.test.ts`. David: `backend/game/UpgradeMinigame.ts`, `backend/game/UpgradeManager.ts`, `backend/equations/EquationFactory.ts` (Oliver’s upgrade generator), `tests/upgrade.test.ts`, `tests/upgradeManager.test.ts`, `tests/upgradeEquation.test.ts` |
| Rest menu | Lianshi | `backend/game/RestMenu.ts`, `src/screens/RestScreen/*`, `tests/restMenu.test.ts` |
| Potion lab: right answer brews a potion | Oliver | `backend/game/Potion.ts`, the `inventory` array in `backend/game/Player.ts` |
| Potion lab: solve a PEMDAS equation | Oliver (equations), Sally (lab logic) | Oliver: `backend/equations/MultiOperationEquation.ts` (its tests are in `tests/equations.test.ts`). Sally: `backend/game/PotionLab.ts`, `src/screens/PotionLabScreen/*`, `tests/potionLab.test.ts` |

Shared files Sprint 2 touched: `backend/game/GameState.ts` (upgrade minigame, potion lab, fight in progress), `backend/game/Player.ts` (potion inventory, healing, stat upgrades), `src/types.ts` and `src/main.ts` (new screens), `src/GameSession.ts`.

## Sprint 3 (bug fixes, music, better UI)

Bugs were fixed across the game, and it was made more fun with music, sound effects and a better UI. New features that the Sprint 1 and Sprint 2 tables don't cover:

| Feature | Owner | Files |
|---|---|---|
| Character art in combat | Arushi | `public/player.png`, `enemy.png` |
| Level map art | Arushi | `public/icon_swords.png`, `icon_campfire.png`, `icon_stairs.png` |
| PEMDAS explanation for wrong answers in the potion lab | Darsh | `backend/equations/wrongAnswerExplanation/PemdasExplanation.ts` |
| End Game button with confirmation | David | `src/EndGameButton.ts`, `src/EndGameConfirmationView.ts`, `tests/endGameButton.test.ts` |
| Combat runs in the browser (keyboard input, fight kept when switching screens) | David | `src/screens/CombatMainScreen/CombatMainScreenController.ts`, `src/GameSession.ts`, `tests/localCombat.test.ts` |
| More game-logic tests | David | `tests/basicMonster.test.ts`, `tests/gameManager.test.ts` |
| Player health bar on every screen | Lianshi | `src/PlayerHealthBar.ts`, `tests/playerHealthBar.test.ts` |
| Title screen art | Ryan | `public/logo.png`, `New Game.png`, `Leaderboard.png` |
| Potion lab art | Ryan | `public/Potion.png` |
| Sound effects in combat | Ryan | `public/punch.mp3`, `click.mp3` (the click is also used on the other screens) |
| Sound effects in the potion lab | Ryan | `public/boom.mp3`, `magic.mp3`, `bubbling.mp3`, `fizzing.mp3` |
| Background music | Sally | `src/BackgroundMusic.ts`, `public/battle_bgm_intro.mp3`, `battle_bgm.ogg`, `map_bgm_intro.ogg`, `map_bgm.ogg`, `rest_bgm_intro.ogg`, `rest_bgm.ogg` |

## Git workflow

1. **`main` always works.** Nobody pushes to it directly; everything goes through a pull request.
2. **One branch per user story or task**, made from the latest `main`:
   `git checkout main` → `git pull` → `git checkout -b feature-level-map`
3. **Keep branches small and short:** a few days at most. Split big stories, for example:
   - `feature-player-and-game-state` (the shared code, merged first)
   - `feature-level-map` (level logic and routes)
   - `feature-level-map-ui` (the map screen)
4. **Open a PR and get one teammate to review** before merging. This also gives you evidence for the course of reviewing each other's work.
5. **After merging, delete the branch** (GitHub offers a button), and everyone runs `git pull` on `main`.
6. **Pull `main` into your branch often** if it lives more than a day or two, so conflicts stay small.

## How the code fits together

| Folder | What's in it |
|---|---|
| `backend/game/` | Game logic with no drawing: the player, levels, combat, rest, potions, upgrades, leaderboard. The folder name is from Sprint 1; no server runs it now. |
| `backend/equations/` | The math questions, plus the hints and wrong-answer explanations for them |
| `src/` | The Konva app: `main.ts`, the shared `GameSession`, and one folder per screen in `src/screens/` |
| `frontend/src/` | The hint and wrong-answer popups, which draw on top of a screen |
| `public/` | Images, music and sound effects |
| `tests/` | Vitest tests; screen tests run in jsdom with `vitest-canvas-mock` |

### Game logic: who uses whom

| File | Uses | What it gives others |
|---|---|---|
| `GameState.ts` | `Player`, `Level`, `PotionLab` | The data for one game: `player`, `level`, `gameOver`, the fight in progress (`combat`), this level's `upgradeMinigame` and `potionLabForLevel()` |
| `GameManager.ts` | `Level` | The game flow: `requireCurrentStop()`, `finishCombat()`, `finishRest()` (see below) |
| `Level.ts` | `LevelNode` | 3 combat stops + 1 rest stop: `currentNode()`, `currentIndex`, `completeCurrent()`, `isComplete()` |
| `LevelNode.ts` | (nothing) | One stop: `type` (`"combat"` or `"rest"`), `difficulty` (= level number), `cleared` |
| `Combat.ts` | `Player`, `Monster`, `EquationFactory`, `Potion` | `currentQuestion()`, `resolveAnswer(answer, questionId)` → right/wrong, HPs, potion effects and win/lose/ongoing, `startNextQuestion()`, `usePotion(index)` |
| `RestStop.ts` | `GameManager` | Entering rest heals the player to full; remembers that the player entered |
| `RestMenu.ts` | `RestStop`, `GameManager` | The three rest choices: upgrade minigame, potion lab, or leave (which calls `finishRest()`) |
| `UpgradeMinigame.ts` | `EquationFactory` | One 60-second times-table round: timer, answer checking, `hasEarnedUpgrade()` |
| `UpgradeManager.ts` | `UpgradeMinigame`, `GameManager` | `startUpgradeMinigame(state)` and `claimUpgrade(state)`; one upgrade per level |
| `PotionLab.ts` | `EquationFactory`, `Potion` | One brewing attempt per level: choose type and recipe, get a PEMDAS equation, `submit(answer)` adds a potion to the inventory |
| `Potion.ts` | (nothing) | Potion types (healing, strength, poison), their effects, and display names |
| `Player.ts` | `Health`, `Potion` | `hp`, `maxHp`, `attack`, `defense` (0 to <1, the fraction of damage blocked), `inventory`, `takeDamage()`, `heal()`, `healFull()`, `applyUpgrade()`, `isDead()` |
| `Health.ts` | (nothing) | Current and max HP that stay between 0 and max: `value`, `max`, `updateHealth()`, `healFull()`, `isZero()` |
| `Monster.ts` | `Health` | Enemy HP and attack; `BasicMonster` extends `Monster` |
| `Leaderboard/FloorLeaderboard.ts` | (nothing) | `recordGame(floor)` and `getSorted()`: the highest floor cleared in each finished game |
| `EquationFactory.ts` | the 3 equation classes | `getEquation({ type: "Combat" \| "Potion" \| "Upgrade" }, difficulty)` → a random equation |
| Each equation class | `RandomEquation` | `getEquation()`, `getAnswer()`, `getType()`, `checkAnswer()` |
| `hints/*`, `wrongAnswerExplanation/*` | `equationUtils` | Step-by-step hints and worked solutions for long multiplication and long division, and a PEMDAS explanation |

### Game flow (GameManager)

A level is `[⚔, ⚔, ⚔, 🏕]`. Combat and rest never change the level directly; they call GameManager, which checks the action fits the current stop and throws `GameFlowError` if it doesn't.

| Function | Who calls it | What it does |
|---|---|---|
| `requireCurrentStop(state, type)` | The combat screen, `RestStop`, `RestMenu`, `UpgradeManager`, before doing anything | Returns the current stop if it's the right type (use `node.difficulty` for the fight) |
| `finishCombat(state, "win" \| "lose")` | `CombatMainScreenController`, when a fight ends | Win → next stop. Lose → `gameOver = true` |
| `finishRest(state)` | `RestMenu`, when the player picks Leave Rest | Clears the rest stop and starts the next level (difficulty + 1). Doesn't heal; `RestStop` does that on entry |

### Screens: who uses whom

Each screen in `src/screens/` has a Controller (handles clicks and calls the game logic), a View (the Konva drawing) and sometimes a Model (what the view shows).

| File | Job |
|---|---|
| `index.html` | Holds the `#container` div and loads `src/main.ts` |
| `src/main.ts` | Creates the Konva stage, every screen controller, both popups and the End Game button; `switchToScreen(...)` hides every screen and shows the one asked for |
| `src/types.ts` | The `Screen` names (`menu`, `map`, `game`, `rest`, `upgrade`, `potion`, `leaderboard`, `gameover`), `View`, `ScreenController` and `ScreenSwitcher` |
| `src/GameSession.ts` | The one `GameState` all screens share, `newGame()`, and the leaderboard |
| `TitleScreen` | New Game → map; Leaderboard → leaderboard |
| `LevelMapScreen` | Shows the floor, cleared stops and HP; GO! opens combat or rest |
| `CombatMainScreen` | The fight: question, answer box, Get Hint, Explain, Potion; win → map, lose → game over |
| `RestScreen` | Heals on entry; menu goes to upgrade, potion lab, or back to the map on the next level |
| `UpgradeMinigameScreen`, `PotionLabScreen` | The two rest minigames; both return to rest |
| `GameOverScreen` | Records the finished game on the leaderboard; back to the title screen |
| `LeaderboardScreen` | Lists finished games by highest floor cleared |
| `HintPopUpController`, `WrongAnswerPopUpController` | Opened by the combat screen (and the potion lab, for wrong answers); they draw over the current screen |

### Example: a player answers a question

1. **CombatMainScreenView** reads the typed answer and calls `handleSubmitClick(42)` on **CombatMainScreenController**.
2. The controller calls `state.combat.resolveAnswer(42, questionId)` on the shared `GameState`.
3. **Combat** checks the answer with `equation.checkAnswer(42)`, damages the enemy (right) or the player (wrong), applies any potion effects, and returns the new HPs and `result`.
4. The controller plays the attack animation and shows feedback. If the answer was wrong, it shows the Explain button, which opens the **wrong-answer popup**.
5. If `result` is `"win"` or `"lose"`, the controller calls `finishCombat(state, result)`, which marks the stop cleared or sets `gameOver`. Then it calls `switchToScreen` for the map or the game-over screen.
