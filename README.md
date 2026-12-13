# Lifeforge

<p align="center"><b>The fastest way to track life in Magic: The Gathering Commander: just type.</b></p>

<p align="center">
  <a href="https://github.com/yetisama/Lifeforge/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/yetisama/Lifeforge?style=flat"></a>
  <a href="https://github.com/yetisama/Lifeforge/commits"><img alt="Last commit" src="https://img.shields.io/github/last-commit/yetisama/Lifeforge"></a>
  <img alt="single file: HTML" src="https://img.shields.io/badge/single%20file-HTML-orange">
  <img alt="dependencies: none" src="https://img.shields.io/badge/dependencies-none-brightgreen">
  <img alt="works offline" src="https://img.shields.io/badge/works-offline-blue">
  <img alt="made for MTG Commander" src="https://img.shields.io/badge/made%20for-MTG%20Commander-8A2BE2">
  <a href="LICENSE"><img alt="License: PolyForm Noncommercial" src="https://img.shields.io/badge/license-PolyForm%20Noncommercial-lightgrey"></a>
</p>

<p align="center">
  <a href="https://yetisama.github.io/Lifeforge/"><img alt="Try it live" src="https://img.shields.io/badge/%E2%96%B6%20Try%20it%20live-Lifeforge-D6C08A?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="Lifeforge on desktop, four players" src="docs/desktop.png" width="100%">
</p>

Lifeforge is a life counter for 1 to 8 players that you can run entirely from the keyboard: type a number, press Enter, done. It also works with taps and the mouse on phones and tablets. The whole app is one HTML file. There is nothing to install, it works offline, and it saves the game in your browser so a refresh never loses it.

## Getting started

- Open `index.html` in any modern browser.
- Or, if GitHub Pages is enabled, use https://yetisama.github.io/Lifeforge/

A new game starts with 2 players at 40 life, and the duel clock starts running as soon as the page loads.

## Screenshots

<table>
  <tr>
    <td align="center"><img alt="Two players face to face on a phone" src="docs/mobile.png" width="300"><br><sub>Phone, face to face</sub></td>
    <td align="center"><img alt="Winner screen with game highlights" src="docs/winner.png" width="480"><br><sub>Winner screen with highlights</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img alt="Game log open next to the players" src="docs/log.png" width="780"><br><sub>Game log (H)</sub></td>
  </tr>
</table>

## Features

### Life tracking
- Type an amount and press Enter to deal damage, or prefix it with `+` to gain life. Amounts take up to 3 digits.
- Starting life: 20, 40 (default) or any custom value from 1 to 999. Changing it mid-game applies on the next New game.
- Each panel shows a short running delta (for example `−6`) after a change.
- Life can go negative. A player at 0 or less is out.
- Layouts: Automatic, Face to face, Same direction, Table ends. Automatic picks face to face on touch devices and same direction elsewhere.

### Commander damage
- Press `K` to mark the next hit as commander damage. With 2 players it arms immediately. With 3 or more, press the attacker's seat number (1 to 8) next.
- Commander damage is tracked per attacker. 21 from a single source knocks a player out.
- Armed mode times out after 8 seconds.

### Poison
- Press `P`, type a number and press Enter to add poison counters. 10 poison knocks a player out.
- Poison mode times out after 6 seconds.

### Monarch
- Press `M` to give or remove the crown for the selected player. Taking it from another player plays its own "steal" sound.

### Players
- 1 to 8 players. Change the count in Settings or with `Alt` + `↑` / `↓`.
- Rename a player by clicking or tapping the name on the panel, or in Settings (up to 18 characters).
- Default names are auto names based on seat color: Blue Wizard, Red Wizard, Green Wizard, and so on. Changing a seat color updates its auto name. Clearing a custom name returns it to the auto name.
- Settings also lets you change each seat's color and move seats up or down in turn order.

### Concede
- Open the `···` menu on a panel and choose Concede (tap twice to confirm). The same menu offers Rejoin the game.
- When one player is left standing, the duel ends and the winner screen appears.

### Undo and game log
- `Ctrl` + `Z` (or `Cmd` + `Z`) undoes the last life change, poison change or concede. It also works from the winner screen, and can bring a finished game back.
- The log (`H`) lists life and poison changes, outs, concedes, monarch changes, coin flips, random picks and the win, each with time of day and duel time.
- Rapid taps on the same player are merged into one log entry.
- The Copy button puts the whole log on the clipboard as plain text.

### Coin flip and dice
- Press `C` to flip a coin (Day or Night) and roll a d6 together.
- With 2 players, an optional toggle assigns Day to seat 1 and Night to seat 2 and announces who starts.
- With 3 or more players, you can pick a random starting player instead.
- Results are written to the log. Animations are skipped if the system prefers reduced motion.

### Game clock
- A duel clock runs from page load. Press `Space` or click the clock to pause and resume. It stops when the duel ends.
- The top bar also shows the current time of day.

### Match recap and sharing
- When a duel ends, the winner screen offers Share image, Copy text, Undo last change and View log.
- Text recap: title, duel time, change count and date, final life per player (with poison and out markers), and highlights.
- Image recap: a 1080 px wide PNG with the winner, final life per player and final stats. You can download it or copy it to the clipboard.
- Download filename: `lifeforge-<winner-slug>-YYYY-MM-DD.png`, for example `lifeforge-blue-wizard-wins-2026-12-13.png`.

### Final stats
- The winner screen shows up to 8 highlights picked from the log, such as Biggest hit, First blood, Commander kill, Longest reign, Comeback, Clutch heal and Poison.
- Turn this off in Settings under "When the game ends".

### Persistence
- The full game state is saved to `localStorage` after every change. Reloading restores life, counters, log, clock, names and settings.

### Other
- Full screen toggle (`F`).
- Requests a screen wake lock so the display stays on during a game, where the browser supports it.
- New game (`R`) asks first: Yes keeps player names, All also resets names to the defaults.

## Keyboard shortcuts

Shortcuts are ignored while you type in a text field. The selected player is the one with the highlighted panel.

| Key | Action |
| --- | --- |
| `0`-`9` | Type an amount (up to 3 digits) |
| `Enter` | Apply the typed amount (default: damage; in poison mode: add poison) |
| `+` or `=` | Make the typed amount a gain |
| `-` or `_` | Make the typed amount damage |
| `Backspace` | Delete the last digit, then clear the sign |
| `↑` / `↓` | +1 / −1 to the selected player (`Shift`: ±5) |
| `←` / `→` | Select previous / next player (mouse hover also selects) |
| `K` | Commander damage; with 3+ players, then `1`-`8` to pick the attacker (`K` again cancels) |
| `P` | Toggle poison mode |
| `M` | Toggle monarch for the selected player |
| `Ctrl`/`Cmd` + `Z` | Undo |
| `H` | Toggle the log |
| `S` | Toggle settings |
| `C` | Coin flip and d6 (flips again if the dialog is open) |
| `V` | Toggle sound on or off |
| `F` | Toggle full screen |
| `R` | Open the restart menu |
| `Space` | Pause or resume the clock |
| `Alt` or `Ctrl` + `↑` / `↓` | Add or remove a player (1 to 8) |
| `Esc` | Cancel typed input, poison or commander mode, a player menu, or close the open drawer or dialog |

Inside dialogs:

| Dialog | Keys |
| --- | --- |
| Restart menu | `Y` restart, `N` or `Esc` cancel, `A` restart and reset names |
| Coin flip | `C` flip again, `Esc` or `Enter` close |
| Share image | `Esc` close |
| Winner screen | `Ctrl`/`Cmd` + `Z` undo |

## Touch and mouse

- Tap the top half of a panel for +1, the bottom half for −1. Hold to repeat.
- Tap `···` on a panel for commander damage, poison, monarch and concede.
- Tap a name to rename that player.
- With a mouse, hovering a panel selects it, so the keyboard shortcuts act on it.
- The counter chip on a panel (poison and commander damage) opens the same menu.

## Sounds

All sounds are synthesized in the browser. Volume has four levels in Settings: Off, Low, Medium (default) and High. `V` toggles sound on and off, and a short chime plays when you turn it on.

| Event | Sound |
| --- | --- |
| Tap +1 / −1 | Short high or low tick (tap up is higher) |
| Damage | Low thud that gets longer and deeper with bigger hits |
| Life gain | Two-note rising chime, with a third note for gains of 5 or more |
| Poison | Quick rising blip pair |
| Player out | Slow falling tone |
| Win | Four-note rising arpeggio |
| Undo | Short falling tone |
| Coin flip | Rapid metallic ticks that slow down |
| Monarch | Short fanfare |
| Steal the crown | Sharp metallic snap, then the monarch fanfare |
| Remove the crown | Two-step falling tone |

## Tech notes

- Single file: `index.html` with HTML, CSS and one `<script>`. Vanilla JavaScript, no dependencies, no build step.
- Sounds use the Web Audio API (oscillators through a compressor). There are no audio files.
- State is stored in `localStorage` under the key `lifeforge-v1`.
- The recap image is drawn on a canvas. It uses the clipboard API for copy and falls back to a normal download link for saving.

## License

Lifeforge is source-available under the [PolyForm Noncommercial License 1.0.0](LICENSE).

You can use, modify and share it for any noncommercial purpose: personal use, your playgroup, and noncommercial organizations such as schools and charities. Selling it, or using it in a commercial product or service, is not allowed without written permission from the author.

Required Notice: Copyright (c) 2026 Carlo Samaniego

## Disclaimer

Lifeforge is unofficial Fan Content permitted under the [Wizards of the Coast Fan Content Policy](https://company.wizards.com/en/legal/fancontentpolicy). Not approved or endorsed by Wizards. Magic: The Gathering is a trademark of Wizards of the Coast LLC.
