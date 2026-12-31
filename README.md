<img src=".github/readme-cover.svg" width="100%" alt="Mastery OS — Build a recall habit." />

[Visual tour](#tour)　·　[**Open Mastery OS ↗**](https://structured-learning.netlify.app/)　·　[Quick start](#guide-1)　·　[Editions](#guide-2)　·　[SM-2 vault](#guide-3)

# Mastery OS

Open one HTML file and choose Standard, Hacker or Zen. Try explaining a concept in your own words, then use the SM-2 vault to schedule a review. Feynman AI is optional.

> **Try a review**  
> Write a question from memory, answer it without looking, then grade the answer. Check the next review date in the vault.

<sub>I built Mastery OS with AI assistance, including GLM and Gemini.</sub>

---

<a name="tour"></a>

## Build a study plan

<a href=".github/walkthrough.jpg"><img src=".github/walkthrough.jpg" width="100%" alt="Mastery OS offers Standard, Hacker and Zen environments." /></a>

<sub>Local browser captures of the single-file app.</sub>

1. Choose a workspace on the opening screen.
2. In **Blueprint**, describe the skill and the evidence that will demonstrate it.
3. Use **Curriculum** to break it into smaller tasks and the vault for later review.

### Define your target

<a href=".github/after.jpg"><img src=".github/after.jpg" width="100%" alt="The Standard workspace opens with a focus timer and the target-definition form." /></a>

The Standard workspace opens with a focus timer and the target-definition form.

## what is this

Mastery OS is a **single-file learning operating system** that runs entirely in your browser. No build steps. No backend. No npm install. Just open the HTML file and start learning.

It combines four science-backed learning tools into one place:

| Tool | What It Does |
|---|---|
| **Blueprint** | Define exactly what you're learning and how you'll prove you learned it |
| **Curriculum** | Break your goal into modules, track completion, interleave with shuffle |
| **Feynman AI** | Explain concepts in your own words — Gemini calls out your gaps ruthlessly |
| **Recall Vault** | SM-2 spaced repetition flashcards that actually schedule your reviews |

Plus a **Pomodoro timer** with streak tracking that persists across sessions.

---

<a name="guide-2"></a>

## the three editions

This is the part I'm most proud of. Same data, same features — completely different vibe.

### 🪟 Standard

Clean. Rounded. macOS-energy. Glassmorphism panels and blue accents. If you like things pretty and intuitive, this is your home.

### 💚 Hacker

Terminal aesthetic. CRT scanline overlay. Square-wave keystroke sounds on every keypress. A cinematic boot sequence. Built-in terminal emulator. File paths as navigation. Green-on-black everything. It feels like you're hacking into your own brain.

### 📜 Zen (Academic)

Paper and ink. Serif typography. Minimal borders. No visual noise. Designed for one thing — **deep focus**. Every pixel exists to get out of your way.

> **Your data is shared across all three.** Switch anytime from Settings. Your flashcards, curriculum, and goals follow you.

---

<a name="guide-1"></a>

## quick start

```bash
# 1. Clone or download the HTML file
git clone https://github.com/HackerO112/Structured-learning.git

# 2. Open it. That's it.
open "Self Directed Learning.html"        # macOS
xdg-open "Self Directed Learning.html"    # linux
start "" "Self Directed Learning.html"       # windows
```

No server needed. `localStorage` handles all persistence.

---

## setting up Feynman AI (optional but recommended)

The AI feature uses Google's Gemini 1.5 Flash. It's free-tier friendly.

1. Go to [Google AI Studio](https://aistudio.google.com/apikey)
2. Generate an API key
3. Open Mastery OS → Settings → Paste the key
4. Start explaining concepts and get called out on your BS

> Without an API key, everything else works perfectly. Only the Feynman chat requires it.

---

<a name="guide-3"></a>

## how the SM-2 vault works

The flashcard system implements the **SuperMemo SM-2 algorithm** — the same one Anki uses:

```
After each review, you grade yourself:
  1 → Again    → Reset to day 1
  3 → Hard     → Small interval increase
  5 → Easy     → Full interval increase (× ease factor)

Cards sort by next review date. Due cards show first.
```

Your ease factor adjusts based on performance. Struggle too much and intervals shrink. Recall effortlessly and they stretch.

---

## project structure

```
MasteryOS/
└── Self Directed Learning.html
```

Single file. ~500 lines of HTML/CSS/JS. No frameworks. No build tools. No node_modules black hole.

---

## the honest part

I'm a 4th semester IT student. I understand code conceptually — I know what a function does, what an API is, how state works. But sitting down and writing it from scratch? That's where I hit a wall.

So I use **GLM** and **Gemini Pro 3.1** to write code for me. And I'm not hiding it.

**Here's what I actually did:**

- Designed the entire UX — the three-edition concept, the layout, the flow
- Understood every system (SM-2 algorithm, Pomodoro logic, Gemini API integration)
- Decided what features matter and what doesn't
- Tested, iterated, and refined the output
- Wrote this README myself

**Here's what AI did:**

- Translated my ideas into syntax
- Handled the CSS gymnastics (flip cards, CRT effects, theme switching)
- Wrote the DOM manipulation logic
- Caught edge cases I'd have spent hours debugging

If you want to call this "not real code" — fair enough. But the **product** is real. The **system design** is real. And honestly? This approach is faster than most people think. Way faster.

I'm open to every improvement. If you see messy code, refactor it. If you see a missing feature, add it. If you think the SM-2 implementation is wrong, fix it. I'll learn from your PR.

---

## features I want to add

- [ ] Export/import data as JSON (so you don't lose everything clearing cookies)
- [ ] Custom Pomodoro durations (currently hardcoded to 25 min)
- [ ] Dark mode for Standard edition
- [ ] Keyboard shortcuts (the Hacker edition has Alt+1-4 partially wired)
- [ ] Statistics dashboard (cards reviewed, accuracy trend, study hours)
- [ ] Markdown support in Feynman responses
- [ ] PWA support — install it as an app on your phone
- [ ] Sound toggle for Hacker mode (some people hate the keystrokes lol)

---

## contributing

I'm genuinely new to open source. But I know the rules:

1. **Fork** the repo
2. **Branch** off `main` (`git checkout -b feature/your-thing`)
3. **Commit** with clear messages
4. **PR** with a short description of what changed

Don't ask permission. If it makes the app better, I'll merge it.

---

## tech details for the curious

| Aspect | Implementation |
|---|---|
| **Styling** | Tailwind CSS via CDN + custom CSS for animations and theme-specific styles |
| **Fonts** | Inter (Standard), Fira Code (Hacker), Merriweather (Zen) |
| **State** | `localStorage` — single JSON object with goals, curriculum, flashcards, pomodoro data |
| **AI** | Gemini 1.5 Flash via REST API, streaming simulation with token-by-token DOM injection |
| **Audio** | Web Audio API — oscillator-based square wave at 400-600Hz, 40ms decay |
| **Spaced Repetition** | SM-2 algorithm with ease factor floor at 1.3 |
| **Animations** | CSS `transform: rotateY(180deg)` for flip cards, `@keyframes` for fade-ins |
| **Theme Switching** | Class-based — `hacker-theme`, `normal-theme`, `zen-theme` on `<body>` |

---

## 🆓 Free alternative to paid tools

Mastery OS is free to use. It replaces several paid study and note-taking subscriptions with one browser file:

| Paid tool | What people pay for | Free alternative in Mastery OS |
| :--- | :--- | :--- |
| **Notion Plus** | Subscription for notes, databases and planning templates | Free single-file learning workspace with blueprints and curriculum tracking |
| **Quizlet Plus** | Subscription for flashcards and study modes | Free Recall Vault with SM-2 spaced-repetition scheduling |
| **RemNote Pro** | Paid study notes and spaced repetition | Free study planner, notes and recall queue with local storage |
| **AnkiMobile** | Paid iPhone flashcard app | Free browser-based SM-2 flashcards that run on any device |
| **Roam Research** | Subscription for networked note-taking | Free zero-setup learning system with curriculum, Feynman AI and flashcards |

## license

MIT — do whatever you want with it. Learn from it, break it, rebuild it better.

---

<div align="center">

**built by a student who asked AI the right questions**

if this helped you study even once, it was worth making.

</div>
