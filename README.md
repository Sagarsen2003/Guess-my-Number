<div align="center">

<img src="./starter/logo.png" alt="Guess My Number Logo" width="84" />

# 🎯 Guess My Number!

**Retro Arcade Number-Guessing Browser Game with Live Score Tracking, High/Low Hints, and Persistent Session Highscore**

Built with vanilla **HTML5**, **CSS3**, and **JavaScript** — guess the hidden number between **1 and 20**, follow instant **Too High / Too Low** feedback, beat your best score across rounds, and restart cleanly without reloading the page.

### [Live Demo — Play Guess My Number!](https://sagarsen2003.github.io/Guess-my-Number/)

[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-GitHub_Pages-60b347?style=for-the-badge&logo=githubpages&logoColor=white)](https://sagarsen2003.github.io/Guess-my-Number/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

Developed by **[Sagar Sengupta](https://github.com/Sagarsen2003)**

</div>

---

## Demo

### Live Working Site & Gameplay Walkthrough

> **Live Website:** https://sagarsen2003.github.io/Guess-my-Number/  
> Live browser capture showing empty-input validation (`⛔ No Number!`), low/high hints (`📉 Too Low!` / `📈 Too High!`) with live score decrement, winning Round 1 (`🎉 Correct Number!`, green `#60b347` celebration backdrop, widened secret box, and Highscore `18`), resetting via **Again!** while keeping the Highscore intact, and winning Round 2 to set a new Highscore of `19`.

<div align="center">
  <img src="./docs/demo/guess-number-demo.gif" alt="Guess My Number Gameplay Walkthrough Demo" width="100%" />
</div>

### Visual Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Initial Game State</strong><br />
      <img src="./docs/screenshots/01-initial-state.png" alt="Initial Guess My Number screen with hidden question mark and starting score 20" />
    </td>
    <td width="50%" align="center">
      <strong>Hint &amp; Score Feedback</strong><br />
      <img src="./docs/screenshots/02-hint-feedback.png" alt="Wrong guess showing Too High hint and decremented score" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Winning State</strong><br />
      <img src="./docs/screenshots/03-player-wins.png" alt="Winning screen with green background, revealed number 13, and updated Highscore" />
    </td>
    <td width="50%" align="center">
      <strong>Game Lost State</strong><br />
      <img src="./docs/screenshots/04-game-lost.png" alt="Game over screen after score reaches 0 while preserving session Highscore" />
    </td>
  </tr>
</table>

---

## How It Works

The entire game runs client-side in the browser using DOM manipulation and in-memory state (`secretNumber`, `score`, `highScore`, and `gameOver`) inside [`starter/script.js`](./starter/script.js), wired to the layout and controls in [`starter/index.html`](./starter/index.html) and styled in [`starter/style.css`](./starter/style.css).

### Step-by-Step Working

1. **Initialization & Secret Number Generation**
   - On page load, `secretNumber` is generated randomly between `1` and `20` via `Math.trunc(Math.random() * 20) + 1`.
   - `score` starts at `20`, `highScore` starts at `0`, `gameOver` starts at `false`, `.number` displays `"?"`, and `.message` shows `"Start guessing..."`.
2. **Input Reading & Empty-Input Guard (`.check` Click Listener)**
   - Clicking **Check!** checks `if (gameOver) return;` so finished rounds cannot be altered until restarted.
   - Reads the `.guess` input and casts it with `Number(...)`. If `!guess` (empty field or `0`), `displayMessage('⛔ No Number!')` warns the player without deducting points.
3. **Win Detection & Highscore Update (`guess === secretNumber`)**
   - Calls `displayMessage('🎉 Correct Number!')`, reveals `secretNumber` inside `.number`, and locks the round (`gameOver = true`).
   - Transitions `body` background from `#222` to `#60b347` and expands `.number` width from `15rem` to `30rem`.
   - Compares `score > highScore`; if higher, updates `highScore` and renders it in `.highscore`.
4. **Wrong Guess Hints & Loss Condition (`guess !== secretNumber`)**
   - While `score > 1`, shows `'📈 Too High!'` when `guess > secretNumber` or `'📉 Too Low!'` otherwise, decrements `score--`, and updates `.score`.
   - When the final point is lost (`score <= 1`), displays `'🤬 You Lost the Game!'`, sets `score = 0` and `gameOver = true`, and updates `.score` to `0`.
5. **Round Reset (`.again` Click Listener)**
   - Restores `score = 20`, generates a fresh `secretNumber`, resets `gameOver = false`, clears `.guess`, resets `.number` to `"?"` (`15rem`), restores `"Start guessing..."`, and returns `body` to `#222` — while keeping `highScore` intact across rounds.

### Behavior Summary

| User Action / Condition | Check in `starter/script.js` | UI &amp; State Outcome |
| :--- | :--- | :--- |
| Round already won or lost | `if (gameOver) return;` | Clicks on **Check!** are ignored until **Again!** is clicked |
| Click **Check!** with empty input or `0` | `!guess` | Shows `⛔ No Number!`; `score` remains unchanged |
| Guess matches `secretNumber` | `guess === secretNumber` | Shows `🎉 Correct Number!`, reveals number, turns `#60b347` green (`30rem` box), updates `highScore` if beaten, sets `gameOver = true` |
| Wrong guess with points left | `guess !== secretNumber && score > 1` | Shows `📈 Too High!` or `📉 Too Low!`; decrements `score` by `1` |
| Wrong guess on final point | `guess !== secretNumber && score <= 1` | Shows `🤬 You Lost the Game!`; sets `score = 0` and `gameOver = true` |
| Click **Again!** | `.again` click handler | Resets `score = 20`, generates new `secretNumber`, resets UI to `#222` / `15rem` / `?`, preserves `highScore` |

### Logic Flow

```mermaid
flowchart TD
    A["Page loads: secretNumber (1-20), score = 20, highScore = 0, gameOver = false"] --> B["Player enters guess and clicks 'Check!'"]
    B --> C{"gameOver is true?"}
    C -- "Yes" --> Z["Ignore click until 'Again!'"]
    C -- "No" --> D{"!guess (empty or 0)?"}
    D -- "Yes" --> E["Show '⛔ No Number!' (score unchanged)"]
    D -- "No" --> F{"guess === secretNumber?"}
    F -- "Yes" --> G["Show '🎉 Correct Number!', reveal number, set #60b347 & 30rem, gameOver = true"]
    G --> H{"score > highScore?"}
    H -- "Yes" --> I["Update highScore & .highscore"]
    H -- "No" --> J["Keep existing highScore"]
    F -- "No" --> K{"score > 1?"}
    K -- "Yes" --> L["Show '📈 Too High!' or '📉 Too Low!', score--"]
    K -- "No" --> M["Show '🤬 You Lost the Game!', score = 0, gameOver = true"]
    N["Player clicks 'Again!'"] --> O["Reset score = 20, new secretNumber, gameOver = false, restore #222 & '?' (keep highScore)"]
```

---

## Key Features

- **Retro Pixel Arcade UI**: Styled with the `'Press Start 2P'` font, high-contrast `#222` dark canvas, `#eee` crisp blocks, and `#60b347` victory screen.
- **Custom Pixel-Art Browser Tab Icon**: Includes `favicon.svg`, `favicon.ico`, `favicon-32x32.png`, and `logo.png` styled to match the mystery block and green accent palette.
- **Instant High / Low Guidance**: Gives immediate directional clues (`📈 Too High!` / `📉 Too Low!`) and input validation (`⛔ No Number!`) on every check.
- **20-Point Countdown & Session Highscore**: Starts every round at `20`, deducts `1` point per wrong guess, and retains your top score across **Again!** resets.
- **Post-Round State Lock**: Prevents accidental score changes or false wins after a round has ended in victory or defeat.
- **Live GitHub Pages Deployment**: Automatically published to GitHub Pages on pushes to `main` via `.github/workflows/deploy.yml`.
- **Zero External Runtime Dependencies**: Built purely with standard HTML5, CSS3, and ES6+ JavaScript.

---

## Project Structure

```text
Guess-my-Number/
├── .github/
│   └── workflows/
│       └── deploy.yml                 # Automated GitHub Pages build & deploy workflow
├── docs/
│   ├── demo/
│   │   └── guess-number-demo.gif      # Animated multi-round gameplay & reset walkthrough
│   └── screenshots/
│       ├── 01-initial-state.png       # Initial game state (Score 20, Highscore 0)
│       ├── 02-hint-feedback.png       # Hint feedback with decremented score
│       ├── 03-player-wins.png         # Winning screen (#60b347 backdrop & number revealed)
│       └── 04-game-lost.png           # Game over state (Score 0, Highscore preserved)
├── starter/
│   ├── .prettierrc                    # Code formatting rules (singleQuote, arrowParens)
│   ├── favicon-32x32.png              # 32×32 PNG browser tab icon
│   ├── favicon.ico                    # Multi-resolution ICO favicon (16×16 & 32×32)
│   ├── favicon.svg                    # Vector pixel-art SVG favicon
│   ├── logo.png                       # 256×256 PNG icon for Apple Touch & README header
│   ├── index.html                     # Game markup, favicon links, number box & controls
│   ├── style.css                      # Retro styling, Press Start 2P font, layout & buttons
│   └── script.js                      # Game state, guess validation, win/loss & reset logic
└── README.md                          # Project documentation, demo & working guide
```

---

## Getting Started

### Prerequisites

- Any modern web browser (Chrome, Edge, Firefox, or Safari)
- Internet connection (to load the `'Press Start 2P'` font from Google Fonts)

### Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Sagarsen2003/Guess-my-Number.git
cd Guess-my-Number

# 2. Serve the starter directory locally
python -m http.server 8000 --directory starter
```

Then open `http://localhost:8000` in your browser (or open [`starter/index.html`](./starter/index.html) directly).

---

## Author

**Sagar Sengupta**
- GitHub: [@Sagarsen2003](https://github.com/Sagarsen2003)

*Built with vanilla HTML5, CSS3, and JavaScript.*
