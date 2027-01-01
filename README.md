# 📓 Daily Coding Log

> A new coding challenge, tip, and reflection prompt — auto-committed every day by GitHub Actions.

![Daily Commit](https://github.com/arjundroid12/daily-coding-log/actions/workflows/daily.yml/badge.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Day](https://img.shields.io/badge/day-187-blue)

## 📅 Today — Friday, January 1, 2027 (Day 187)

### 🧠 Challenge: Valid Parentheses
**Easy** · Stacks

Given a string containing just the characters `(`, `)`, `{`, `}`, `[`, `]`, determine if the input string is valid. Open brackets must be closed by the same type, in the correct order.

👉 [Full challenge + solution](./logs/2027-01-01.md)

### 💡 Tip: Top-level `await` works in ES modules
In `.mjs` files (or with `"type": "module"` in package.json), you can use `await` at the top level — no wrapping IIFE needed:

---

## 🗂️ Archive

All daily logs are saved in [`./logs/`](./logs/) as `YYYY-MM-DD.md` files.

- [2027-01-01](./logs/2027-01-01.md)
- [2026-12-31](./logs/2026-12-31.md)
- [2026-12-30](./logs/2026-12-30.md)
- [2026-12-29](./logs/2026-12-29.md)
- [2026-12-28](./logs/2026-12-28.md)
- [2026-12-27](./logs/2026-12-27.md)
- [2026-12-26](./logs/2026-12-26.md)
- [2026-12-25](./logs/2026-12-25.md)
- [2026-12-24](./logs/2026-12-24.md)
- [2026-12-23](./logs/2026-12-23.md)
- [2026-12-22](./logs/2026-12-22.md)
- [2026-12-21](./logs/2026-12-21.md)
- [2026-12-20](./logs/2026-12-20.md)
- [2026-12-19](./logs/2026-12-19.md)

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
