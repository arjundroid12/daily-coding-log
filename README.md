# 📓 Daily Coding Log

> A new coding challenge, tip, and reflection prompt — auto-committed every day by GitHub Actions.

![Daily Commit](https://github.com/arjundroid12/daily-coding-log/actions/workflows/daily.yml/badge.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Day](https://img.shields.io/badge/day-160-blue)

## 📅 Today — Saturday, December 5, 2026 (Day 160)

### 🧠 Challenge: Merge Two Sorted Arrays
**Medium** · Arrays / Two Pointers

Given two sorted arrays `a` and `b`, merge them into a single sorted array.

👉 [Full challenge + solution](./logs/2026-12-05.md)

### 💡 Tip: Top-level `await` works in ES modules
In `.mjs` files (or with `"type": "module"` in package.json), you can use `await` at the top level — no wrapping IIFE needed:

---

## 🗂️ Archive

All daily logs are saved in [`./logs/`](./logs/) as `YYYY-MM-DD.md` files.

- [2026-12-05](./logs/2026-12-05.md)
- [2026-12-04](./logs/2026-12-04.md)
- [2026-12-03](./logs/2026-12-03.md)
- [2026-12-02](./logs/2026-12-02.md)
- [2026-12-01](./logs/2026-12-01.md)
- [2026-11-29](./logs/2026-11-29.md)
- [2026-11-28](./logs/2026-11-28.md)
- [2026-11-27](./logs/2026-11-27.md)
- [2026-11-26](./logs/2026-11-26.md)
- [2026-11-25](./logs/2026-11-25.md)
- [2026-11-24](./logs/2026-11-24.md)
- [2026-11-23](./logs/2026-11-23.md)
- [2026-11-22](./logs/2026-11-22.md)
- [2026-11-21](./logs/2026-11-21.md)

---

## ⚙️ How It Works

1. **GitHub Action** (`.github/workflows/daily.yml`) runs on a schedule (multiple times daily, commits at random times between 9 AM - 10 PM IST)
2. **`scripts/generate-daily.mjs`** picks a random challenge and tip, generates today's markdown log, and updates this README
3. The Action commits and pushes the changes — green square unlocked for today ✅

## 📚 Challenge Pool

Challenges live in [`./challenges/`](./challenges/) as JSON files. Want to add more? Open a PR!

| File | Topic | Count |
|------|-------|-------|
| [`challenges/algorithms.json`](./challenges/algorithms.json) | Arrays / Hash Maps | 20 |

## 💡 Tips Pool

Tips live in [`./data/tips.json`](./data/tips.json).

## 🤝 Contributing

Found a bug in a solution? Have a better approach? Want to add a challenge?
PRs are welcome — that's how we all learn!

## 📄 License

MIT © Arjun Vashishtha
