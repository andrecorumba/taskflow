# ⏱ TaskFlow

A sleek, modern **task timer** web application designed to help you organize, time, and conquer your tasks in focused sessions.

![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

---

## ✨ Features

- **Task Queue** — Add multiple tasks with custom durations (hours & minutes) and manage them in an ordered queue.
- **Sequential Timer** — Start a session that automatically progresses through your task queue one by one.
- **Countdown Ring** — Beautiful SVG circular progress indicator with smooth gradient animations.
- **Overtime Tracking** — When a task exceeds its allocated time, the timer switches to overtime mode with visual warnings and an extra-time counter.
- **Pause / Resume** — Pause and resume anytime during a session.
- **Session Summary** — View a completion screen with stats: total tasks, total time spent, and total overtime.
- **Restart Session** — Quickly restart the same session to run it again.
- **Keyboard Support** — Press `Enter` to quickly add tasks.

## 🎨 Design

TaskFlow features a premium dark UI built with:

- **Outfit** + **JetBrains Mono** fonts from Google Fonts
- Glassmorphism-style cards with subtle blur effects
- Dynamic gradient background animations
- SVG noise texture overlay
- Smooth micro-animations and transitions
- Fully responsive layout (mobile-friendly)

## 🚀 Getting Started

No build tools or dependencies required. Just open the file in your browser:

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/taskflow.git
cd taskflow

# Open in your browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or simply double-click `index.html`.

## 📖 Usage

1. **Add tasks** — Enter a task name, set the duration (hours/minutes), and click **Add** (or press `Enter`).
2. **Review your queue** — See all tasks listed with their estimated durations and the total estimated time.
3. **Start the session** — Click **Start Session** to begin the countdown timer for your first task.
4. **Work through tasks** — The timer counts down for each task. When time runs out, it switches to overtime mode so you can finish up.
5. **Finish & move on** — Click **Finish Task** to move to the next task in the queue.
6. **Session complete** — After the last task, view your session summary with total time and overtime stats.

## 🏗 Project Structure

```
taskflow/
└── index.html    # Single-file application (HTML + CSS + JS)
```

The entire application is contained in a single `index.html` file — no external dependencies beyond Google Fonts (loaded via CDN).

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Semantic structure |
| CSS3 | Custom properties, animations, gradients, responsive design |
| Vanilla JS | State management, DOM manipulation, timer logic |
| SVG | Circular countdown ring with gradient strokes |
| Google Fonts | Outfit (UI) + JetBrains Mono (monospace) |

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
