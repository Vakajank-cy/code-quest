# Code Quest

Learn programming by guiding a rover across a red planet with real JavaScript.

![Code Quest](docs/screenshot-1.png)

## Open it

- **In the browser:** https://vakajank-cy.github.io/vakajank-cy-github-io/play/code-quest/
- **On your computer:** download `code-quest.html` from [Releases](../../releases/latest) and double-click it.

It works on phones and computers. There is nothing to install, and your progress is saved in your browser.

## What it has

- 12 levels: commands, turns, `for`, `while`, `if`, functions, variables and arrays
- A real code editor with colours, line numbers and errors that point to the right line
- Two stars per level: one for solving it, one for short code
- A solution for every level when you are stuck
- Lithuanian, Russian and English

## How it is built

One file, `index.html`: plain HTML, CSS and JavaScript, no build step. Your code runs in a separate Web Worker, so an endless loop cannot freeze the page. Levels are small text maps in the `LV` array; adding a level means adding one object.

## License

[MIT](LICENSE)
