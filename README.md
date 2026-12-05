# 🎂 Voice Age Calculator

An elegant, colorful **Age Calculator** with **voice-based date of birth input**, built with pure HTML, CSS, and JavaScript. No frameworks, no dependencies — just open it in a browser!

![Age Calculator Preview](https://img.shields.io/badge/UI-Colorful%20%26%20Elegant-9b5de5?style=for-the-badge)
![Voice](https://img.shields.io/badge/Voice%20Input-Web%20Speech%20API-f15bb5?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-4b2e8c?style=for-the-badge)

---

## ✨ Features

- 🎤 **Voice Input** — Speak your birth date (e.g., *"May 15 1995"*) using the Web Speech API
- 🎨 **Elegant Colorful UI** — Gradient backgrounds, glassmorphism, smooth animations
- 📅 **Manual Date Picker** — Fallback for browsers without voice support
- 🧮 **Precise Age Calculation** — Years, months, days + days since last birthday
- 📱 **Fully Responsive** — Works on mobile, tablet, and desktop
- ⚡ **Zero Dependencies** — No npm, no build step, no framework

---

## 🚀 Live Demo

> Open `index.html` in any modern browser (Chrome/Edge recommended for voice input).

Or enable **GitHub Pages** (see below) to host it live for free.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Structure |
| CSS3 | Styling, gradients, animations |
| Vanilla JavaScript | Logic + Web Speech API |
| Font Awesome | Icons |

---

## 🎤 How to Use Voice Input

1. Click **"Speak your birth date"**
2. Allow microphone access when prompted
3. Say your birth date clearly, e.g.:
   - `"May 15 1995"`
   - `"15 May 1995"`
   - `"5/15/1995"`
4. The date is auto-filled and age is calculated instantly

> ⚠️ Voice input requires **Chrome, Edge, or Safari** and a **secure context** (`https://` or `localhost`).

---

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/YOUR-USERNAME/age-calculator.git

# Navigate into the folder
cd age-calculator

# Open in browser
open index.html     # macOS
start index.html    # Windows
xdg-open index.html # Linux
