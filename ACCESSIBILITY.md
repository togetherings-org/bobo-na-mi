# Accessibility

What Bobo na Mi does so that everyone can play it, and what it doesn't do yet. If something stops you from playing,
please [open an issue](../../issues/new/choose) and say what you use (a keyboard, a screen reader, a phone ...):
we'd like to fix it.

## From Edugame Kit

Bobo na Mi turns the kit's header off (`"header": false`), so the puzzle has the whole screen. Options on the title
menu opens the kit's Options panel: appearance (light, dark or automatic), text size, language and the game's own
options. Its keys are on a screen of their own (Keys), where they can be changed. Its website's front page has the
kit's header, with How to play (the keys), About and Options (appearance and text size, which carry into the game).

## What Bobo na Mi does

- **Keyboard:** the arrow keys or W A S D move, and undo and restart have keys of their own.
- **Touch:** an arrow pad on screen.
- **Text size:** the menus' text is sized in `rem`, so it grows with the kit's text size option.
- **Light and dark:** the menus follow the kit's appearance option; the puzzle board stays dark in both.
- **Time:** there's no time limit; puzzles can take as long as they take.

## Known gaps

- **Screen readers:** the puzzles are drawn on a canvas, so a screen reader can't read them.
- **About:** the game has no About button; the kit's About panel is on its website's front page only.
- **Motion:** the game's animations don't stop when the device asks for less motion.

## Not checked yet

- **Colour:** whether the word tiles can be told apart with colour blindness (each also has its word on it).

Edugame Kit's [docs/ACCESSIBILITY.md](https://github.com/togetherings-org/edugame-kit/blob/main/docs/ACCESSIBILITY.md)
explains each of these and how to check them.
