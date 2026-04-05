# 🍅 Pomodoro Timer

A clean desktop Pomodoro productivity timer built with Python's built-in Tkinter. Follows the classic Pomodoro technique — 25 minutes of focused work, followed by short and long breaks, with checkmark tracking for completed sessions.

---

## ⏱️ How It Works

| Session | Duration |
|---------|----------|
| 🟢 Work | 25 minutes |
| 🩷 Short Break | 5 minutes |
| 🔴 Long Break | 20 minutes |

- Every **2 rounds** → Short Break
- Every **8 rounds** → Long Break
- Completed work sessions are tracked with **✔ checkmarks**
- Timer cycles automatically — no need to click between sessions

---

## ✨ Features

- ⏳ **Auto-cycling** — moves through work/break sessions automatically
- ✅ **Checkmark tracker** — shows how many work sessions you've completed
- 🔄 **Reset button** — cancel and restart at any time
- 🛡️ **Timer guard** — prevents duplicate timers if Start is clicked multiple times

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| Tkinter | Built-in GUI framework |

> No external packages required — runs with a standard Python installation.

---

## 🚀 Getting Started

### Run the app
```bash
python main.py
```

> Make sure `tomato.png` is in the same directory as `main.py`.

---

## 📁 Project Structure

```
pomodoro-timer/
├── main.py        # Timer logic & UI
├── tomato.png     # Tomato icon
└── README.md
```

---

## 📸 Preview

![Pomodoro Timer Preview](preview.png)

---

## 📌 Roadmap

- [ ] Desktop notification when session ends
- [ ] Custom work/break durations via settings
- [ ] Sound alert at end of each session
- [ ] Daily session history log

---

## 👨‍💻 Author

**Abdelrahman**
