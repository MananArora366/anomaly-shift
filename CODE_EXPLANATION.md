# Anomaly Shift: Code Guide

How the game works, file by file. For features, controls and setup, see the [README](README.md).

Anomaly Shift is a five-page browser game written in plain HTML, CSS and JavaScript. It has no framework, game engine or build step. It began as coursework for CST 2120 Web Applications and Databases at Middlesex University Dubai.

---

## 1. Files

| File | What it does |
| :--- | :--- |
| `index.html` | Home page, how to play, and guest entry |
| `login.html`, `register.html` | Account pages |
| `game.html` | The checkpoint: status bar, visitor window, badge, logbook, phone and decision buttons |
| `rankings.html` | Leaderboard for registered officers |
| `css/style.css` | One stylesheet shared by every page |
| `js/auth.js` | Registration, login, guest access, logout and password hashing |
| `js/app.js` | Shows or hides page sections by login state, draws the rankings, connects account buttons |
| `js/start.js` | Creates the game and starts it |
| `js/Game.js` | `AnomalyGame`: runs the game and keeps the score |
| `js/ShiftManager.js` | `ShiftManager`: data for the three shifts, and their themes |
| `js/Visitor.js` | `Visitor`: one visitor's details, and whether a decision about them is correct |
| `js/DeskStation.js` | `DeskStation`: logbook, phone, sounds and gate status |

`auth.js` and `app.js` are ordinary scripts loaded on every page. The game files are ES modules loaded only by `game.html`:

```
game.html
└── start.js
    └── Game.js (AnomalyGame)
        ├── Visitor.js
        ├── DeskStation.js
        └── ShiftManager.js
```

---

## 2. How a game runs

1. `start.js` creates an `AnomalyGame` and calls `init()`.
2. `init()` connects the buttons and looks for a logged-in officer or guest. If there is none, it shows the locked screen and stops.
3. `loadShift(1)` resets the score and strikes, shuffles the four visitors, applies the shift's theme and fills in the logbook.
4. `renderCurrentVisitor()` creates a `Visitor` and shows the badge, dialogue and portrait.
5. The player authorizes the visitor or sounds the alarm. Both go through `handleDecision()`.
6. `handleDecision()` updates the score or strikes, plays a sound and explains the result.
7. After five seconds, `nextVisitor()` shows the next visitor or loads the next shift.
8. The game ends after three strikes or the last visitor of shift 3. `saveHighScore()` then runs and the **Play again** button appears.

`isProcessing` is `true` from a decision until the next visitor appears. It stops a second click or key press from counting twice.

### Scoring

| Event | Result |
| :--- | :--- |
| Correct decision | +500 points |
| Wrong decision | One strike |
| Three strikes | Game over |

There are 12 visitors, so the highest score is 6,000. Accuracy is correct decisions divided by all decisions, rounded to a whole percentage.

---

## 3. The three shifts

The four visitors in each shift are shuffled with the Fisher-Yates algorithm, so their order changes between games. **The tables below contain spoilers.**

### Shift 1: check the expiry date (23:00 to 02:00)

The current year in the game is 2026.

| Visitor | Badge expiry | Correct decision |
| :--- | :--- | :--- |
| Elias Voss | 11/2027 | Authorize |
| Marcus Chen | 10/2025 | Alarm: expired |
| Sarah Jenkins | 09/2027 | Authorize |
| Raymond Cruz | 04/2024 | Alarm: expired |

### Shift 2: phone to verify (02:00 to 05:00, amber theme)

Visitors missing from the logbook must be checked by phone.

| Visitor | How to check | Correct decision |
| :--- | :--- | :--- |
| Dr. Aris Thorne | Dial 311 | Authorize |
| Officer Vance | Dial 100 | Alarm: no relief guard was sent |
| Clara Oswald | Dial 204 | Authorize |
| Elena Rostova | Listed in the logbook | Authorize |

### Shift 3: compare records (05:00 to 07:00, red theme)

| Visitor | What to notice | Correct decision |
| :--- | :--- | :--- |
| Viktor Haas | Badge says Research, logbook code is Maintenance | Alarm |
| Maya Lin | Department and code match | Authorize |
| Elias Voss | Already cleared at 23:00 | Alarm: duplicate identity |
| Dr. Isaac Sterling | Department and code match | Authorize |

---

## 4. Desk, phone and visuals

- **Phone:** `dialPhone()` collects digits. At three digits it checks for extension 100, 204 or 311, and shows an error for anything else. `*` and `#` clear the display.
- **Sounds:** `playSound()` plays a stamp, alarm or keypad beep with the browser's `Audio` object.
- **Portraits:** each visitor is an SVG sprite sheet. CSS moves the background position to show the visitor presenting a badge.
- **Themes:** `applyTheme()` adds `shift-amber` or `shift-red` to the desk, and the stylesheet does the rest.
- **Keyboard:** `A` authorizes and `Space` sounds the alarm. Held-down keys are ignored.

---

## 5. Accounts and passwords

`registerUser()` checks that every field is filled in, the password has at least 4 characters, the phone number has at least 9 digits, and the username is neither reserved nor taken. Messages appear on the page, not in pop-ups.

Passwords are never saved as plain text:

1. `createPasswordRecord()` makes a random 16-byte salt.
2. `hashPassword()` runs PBKDF2 with SHA-256 for 600,000 iterations, using the browser's Web Crypto API.
3. Only the salt and hash are saved.
4. At login, the entered password is hashed with the saved salt and the two hashes are compared.

`upgradeStoredPasswords()` converts accounts saved by an older version that kept plain-text passwords.

### What is stored in the browser

| Key | Storage | Contents |
| :--- | :--- | :--- |
| `users` | `localStorage` | Username, phone, address, salt and hash |
| `loggedInOfficer` | `localStorage` for officers, `sessionStorage` for guests | Current user |
| `rememberedUsername` | `localStorage` | Username only, if "Remember me" is ticked |
| `highScores` | `localStorage` | Each officer's best result |
| `guestScore` | `sessionStorage` | The guest's latest result |

---

## 6. Rankings

`saveHighScore()` keeps one result per officer and replaces it only when the new score is higher. `renderRankings()` sorts the results from highest to lowest score and builds the table.

Officer names are added with `textContent`, not `innerHTML`, so a username containing HTML is shown as text and can't run as code.

Guests can play, but they can't see the leaderboard. Their score lasts only for the session.

---

## 7. Design decisions

**Why no game engine?** The game is mostly text, tables and buttons, which HTML and CSS already handle well. That keeps it small and quick to load.

**Why classes and modules?** Each class has one job. Shift data can change in `ShiftManager` without touching the scoring in `AnomalyGame`.

**Why is the shift data separate from the game logic?** Editing a visitor means changing an object, not writing new `if` statements.

---

## 8. Known limits

- **Login is a demo, not real security.** Everything runs in the browser, so anyone using that browser can read or change the saved data. A real version would need a server and a database.
- **Scores stay in one browser.** There is no shared online leaderboard.
- **The phone gives fixed answers.** Each extension always gives the same reply, whoever is at the desk.
- **There is no mute button.** `playSound()` checks a `gameMuted` setting, but no page lets the player change it.
- **There are no automated tests.**
