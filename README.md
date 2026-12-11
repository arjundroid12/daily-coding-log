# 📓 Daily Coding Log

> A new coding challenge, tip, and reflection prompt — auto-committed every day by GitHub Actions.

![Daily Commit](https://github.com/arjundroid12/daily-coding-log/actions/workflows/daily.yml/badge.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Day](https://img.shields.io/badge/day-166-blue)

## 📅 Today — Friday, December 11, 2026 (Day 166)

### 🧠 Challenge: Throttle Function
**Medium** · Closures / Async

Implement a `throttle(func, limit)` function that ensures `func` is called at most once per `limit` ms.

👉 [Full challenge + solution](./logs/2026-12-11.md)

### 💡 Tip: Use `??` (nullish coalescing) instead of `||` for default values
`||` treats `0`, `''`, `false`, `NaN` as falsy — usually not what you want for defaults.

---

## 🗂️ Archive

All daily logs are saved in [`./logs/`](./logs/) as `YYYY-MM-DD.md` files.

- [2026-12-11](./logs/2026-12-11.md)
- [2026-12-10](./logs/2026-12-10.md)
- [2026-12-09](./logs/2026-12-09.md)
- [2026-12-08](./logs/2026-12-08.md)
- [2026-12-07](./logs/2026-12-07.md)
- [2026-12-06](./logs/2026-12-06.md)
- [2026-12-05](./logs/2026-12-05.md)
- [2026-12-04](./logs/2026-12-04.md)
- [2026-12-03](./logs/2026-12-03.md)
- [2026-12-02](./logs/2026-12-02.md)
- [2026-12-01](./logs/2026-12-01.md)
- [2026-11-29](./logs/2026-11-29.md)
- [2026-11-28](./logs/2026-11-28.md)
- [2026-11-27](./logs/2026-11-27.md)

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
