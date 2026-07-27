# ProHub — Brain Gym for Students
 
A free, single-file browser app packed with memory games, quick-reflex games, and a quiz maker/taker — built to help students sharpen memory, focus, and recall. No installs, no accounts, no backend — just open `index.html` in a browser.
 
## 🎮 What's inside
 
**Memory & focus games**
- 🧩 Memory Match — flip cards and find every pair
- 🎵 Simon Says — repeat a growing color sequence
- 🔢 Number Memory — recall a growing string of digits
- 📝 Word Recall — study a word list, then pick out what you saw
- ▦ Pattern Grid — repeat a spatial tile sequence
- 🌈 Color Focus — a Stroop-effect attention drill
**Quick / fun games**
- 🔷 2048
- ⭕ Tic-Tac-Toe (vs. an unbeatable computer)
- 🐹 Whack-a-Mole
- 🐍 Snake
- ⚡ Reaction Time tester
- ➗ Math Blitz
- 🔤 Word Scramble
- ✊ Rock Paper Scissors
**📋 Quiz Zone**
- **Topic Quiz** — pick from Math, Science, History, Geography, or English and get a randomly generated quiz
- **Create Quiz** — build your own multiple-choice quiz and save it
- **My Quizzes** — take or delete any quiz you've created
Every game tracks a personal best. Since the site has no server, each browser holds its own local storage — the first time someone plays, they enter their name, and their scores are kept separate from anyone else using the same computer (with a "Switch player" button to hand it off to the next student).
 
## 🚀 Play it live
 
If this repo has GitHub Pages enabled, the site is live at:
 
```
https://Pragun-code.github.io/ProHub/
```
 
## 🛠 Run it locally
 
No build step, no dependencies. Just:
 
1. Download `index.html` from this repo.
2. Double-click it, or open it in any modern browser.
## 📦 Deploying your own copy to GitHub Pages
 
1. Push `index.html` to the root of this repository.
2. Go to **Settings → Pages**.
3. Under "Build and deployment," set **Source** to "Deploy from a branch," choose the `main` branch and `/ (root)` folder, then save.
4. GitHub will give you a live URL within a minute or two.
## 💾 How scores are saved
 
- All progress is saved with the browser's `localStorage` — nothing is sent to a server.
- Scores are namespaced per player name, so a shared classroom computer can be used by multiple students without overwriting each other's high scores.
- Clearing browser data/history will erase saved scores and custom quizzes.
## 🧱 Tech
 
Just one file — HTML, CSS, and vanilla JavaScript. No frameworks, no build tools, no external services besides an optional Google Fonts import for the display typeface.
 
## 📄 License
 
Free to use, modify, and share for classrooms and personal projects.
 
