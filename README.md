# 🎯 FocusFlow

> Productivity Suite — AI-generated full-stack web application

Deep work timer with focus sessions, distraction blocking, daily goal tracking, and productivity score analytics.

**Built by [MiMo](https://100t.xiaomimimo.com/)** 🤖

---

## 📸 Screenshots

### Dashboard View
![FocusFlow Dashboard](screenshots/project_FocusFlow_dashboard.png)

### Full Page
![FocusFlow Full Page](screenshots/project_FocusFlow_full.png)

---

## ✨ Features

- Focus session timer
- Daily goal progress
- Productivity score
- Session history log
- Break reminders
- Weekly report chart

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│                  FocusFlow Frontend                  │
├─────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ index.html│  │ style.css │  │  script.js   │  │
│  │  (Layout) │  │ (Styling) │  │ (Logic+Data) │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
│        │              │              │           │
│        └──────────────┼──────────────┘           │
│                       │                          │
│              ┌────────▼────────┐                 │
│              │   DOM Rendering  │                 │
│              │   Event Handlers │                 │
│              │   Chart Canvas   │                 │
│              └─────────────────┘                 │
└─────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/Kania-agent/FocusFlow.git
cd FocusFlow

# Install & Run
npm install
npm start
```

---

## 🛠️ Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Flexbox + Grid layout, responsive design
- **JavaScript** (ES6+) — DOM manipulation, Canvas API
- **Canvas API** — Data visualization charts

---

## 📄 License

MIT © Kania-agent

---

*This project was built as part of the [MiMo](https://100t.xiaomimimo.com/) developer grant program.*
