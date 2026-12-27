# Changelog
- **LICENSE** now says that the MIT licence covers the code but not the art, as the README already did.
- README: "Get the game" says **Download it** (was "For schools"): anyone can play. (#16)

## 0.2.0

- **Edugame Kit 0.7.0, and the website's front page:** the front page has the kit's header with the icon, How to
  play (the keys), About and Options. Options there has appearance and text size, and the choice carries into the
  game. The game itself still fills the whole screen.
- **The website lists Bobo na Mi as a puzzle** (`"puzzles"` in the manifest's catalogue themes).
- ACCESSIBILITY.md now says what the title menu's Options holds (appearance, text size, language), which it said
  wasn't shown.
- **The icon:** its dark square has a lighter edge, so it shows on dark pages, and the MI tile's letters are drawn as shapes, so they look the same on every device (Edugame Kit's docs/ICONS.md).
- **EduGame Kit.** Bobo na Mi is now a Saved Game made with the kit. One zip works in Kolibri
  (through Kolibri Studio), Moodle and other SCORM 1.2 learning systems, and RACHEL. Each learner's
  progress is kept in their account (or the browser), with no scores. When every main level is
  solved, Kolibri shows the activity as done.
- **GitHub Pages:** anyone can play it at https://togetherings.github.io/bobo-na-mi/.
- **New pictures** from the Petixel packs: Bobo, Titi and Padi in four directions with walking
  frames, the flag, key, door, rock and wall, word tiles spelled with the Prototype letters, touch
  buttons and the dialog frame. The packs stay out of git; `tools/build_assets.py` builds `assets/`.
- **Translations:** every word is in `lang/`, in English and French. Word and level meanings are
  translated; the Krio words and level names stay Krio.
- **Options** are in the kit's panel: appearance (light or dark), language, on-screen buttons,
  sound and rule meanings. Keys keep their own screen.
- **Level codes:** levels in Your levels are kept in the save as short codes, and Export and Import
  share them. Version 0.1 JSON still imports.
- **Fixed:** tapping Back or Restart on a phone could also press the button that appeared in the
  same place.
- Saves happen straight away after each change, because Kolibri drops a save made as the learner
  leaves.
- Kolibri Games' attempts, coach challenges and time limits are gone: Saved Games have no scores.
  Coaches can still hide the level editor on the games page.
- Workflows from the kit's starter: Build (checks, zips, the real-Kolibri test, a browser test,
  "Checks passed") and GitHub Pages. Zips are attached to releases instead of committed.
- Checks on Edugame Kit 0.6.5: the kit's own Build, Browser, Real Kolibri, and Games page workflows at a release (was the kit's main branch), with Dependabot to move it on.
- Edugame Kit 0.6.6 (its games page check now opens the game a second time for real). ACCESSIBILITY.md says what Bobo na Mi does so that everyone can play it, and its known gaps. For the website: a `catalogue` section in edugame.json (a game) and a `subtitle` word.
- Edugame Kit 0.6.7 (was 0.6.6): each zip has a picture of the icon for RACHEL's home page, the website has a tab
  icon and an icon for phones' home screens, and each release has the icon's sizes in `<game>-<version>-icons.zip` (with a
  wide picture for Kolibri Studio). The Faya Games website now builds again by itself when the game's site is published
  (`secrets: inherit` in `pages.yml`).
- The website moved to **faya.games** (it was faya.togetherings.org, which still leads there), so links to it changed.
- **Edugame Kit 0.8.1** (was 0.7.0): each release also gets a ZIM file of the whole game, for Kiwix.
- The README starts with the icon beside the name, and links to what's next.

## 0.1.0

- **Kolibri Games.** Bobo na Mi is now a Free-play Game for
  [Kolibri Games](https://github.com/togetherings/kolibri-games). Learners sign in with Kolibri,
  and their progress, settings, keys and own levels are saved on the server, so they follow the
  learner to any device.
- **Attempts and scores.** Each main level played is an attempt, scored by the number of moves in
  the solution. Coaches see every move.
- **Challenges.** Coaches can choose one level for a challenge, and the scoreboard ranks the
  fewest moves. The win screen shows the learner's place. A "Time is up" screen appears when a
  time limit runs out or the challenge closes.
- **Coach settings:** choose the level, and show or hide the level editor.
- Main levels have fixed ids, so saves and challenges keep working when levels are added or
  reordered.
- Each level shows the fewest moves used.
- The editor shows how full the save is, and Export offers Copy only inside Kolibri Games
  (downloads are blocked there).
- The project now lives at github.com/togetherings/bobo-na-mi, with tests and a build script.

## 0.0.1

- First playable version: 9 levels, Bobo, Titi and Padi, 24 Krio words, undo, restart and wait,
  remappable keys, touch controls, a level editor with save, export and import, and a word list.
  Ran as a plain Kolibri HTML5 app.
