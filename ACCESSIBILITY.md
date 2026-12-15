# Accessibility

What Bobo na Mi does so that everyone can play it, and what it doesn't do yet. If something stops you from playing,
please [open an issue](../../issues/new/choose) and say what you use (a keyboard, a screen reader, a phone ...):
we'd like to fix it.

## From Edugame Kit

Bobo na Mi turns the kit's header off (`"header": false`): its keys are on a screen of their own, and the kit's
Options (themes, text size, language) and About panel aren't shown.

## What Bobo na Mi does

- **Keyboard:** the arrow keys or W A S D move, and undo and restart have keys of their own.
- **Touch:** an arrow pad on screen.
- **Text size:** the menus' text is sized in `rem`.
- **Time:** there's no time limit; puzzles can take as long as they take.

## Known gaps

- **Screen readers:** the puzzles are drawn on a canvas, so a screen reader can't read them.
- **Only dark colours** (`"theme": "dark"`), and no Text size option, since the kit's Options aren't shown.
- **Motion:** the game's animations don't stop when the device asks for less motion.

## Not checked yet

- **Colour:** whether the word tiles can be told apart with colour blindness (each also has its word on it).

Edugame Kit's [docs/ACCESSIBILITY.md](https://github.com/togetherings-org/edugame-kit/blob/main/docs/ACCESSIBILITY.md)
explains each of these and how to check them.
