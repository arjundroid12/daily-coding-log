# 📓 Daily Coding Log

> A new coding challenge, tip, and reflection prompt — auto-committed every day by GitHub Actions.

![Daily Commit](https://github.com/arjundroid12/daily-coding-log/actions/workflows/daily.yml/badge.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Day](https://img.shields.io/badge/day-176-blue)

## 📅 Today — Monday, December 21, 2026 (Day 176)

### 🧠 Challenge: FizzBuzz
**Easy** · Loops / Conditionals

Print numbers 1 to 100. For multiples of 3, print 'Fizz' instead of the number. For multiples of 5, print 'Buzz'. For multiples of both 3 and 5, print 'FizzBuzz'.

👉 [Full challenge + solution](./logs/2026-12-21.md)

### 💡 Tip: Use `Array.from()` with a mapper for clean transforms
`Array.from()` accepts a map function as its second argument — cleaner than `.map()` after `.fill()`.

---

## 🗂️ Archive

All daily logs are saved in [`./logs/`](./logs/) as `YYYY-MM-DD.md` files.

- [2026-12-21](./logs/2026-12-21.md)
- [2026-12-20](./logs/2026-12-20.md)
- [2026-12-19](./logs/2026-12-19.md)
- [2026-12-18](./logs/2026-12-18.md)
- [2026-12-17](./logs/2026-12-17.md)
- [2026-12-16](./logs/2026-12-16.md)
- [2026-12-15](./logs/2026-12-15.md)
- [2026-12-14](./logs/2026-12-14.md)
- [2026-12-13](./logs/2026-12-13.md)
- [2026-12-12](./logs/2026-12-12.md)
- [2026-12-11](./logs/2026-12-11.md)
- [2026-12-10](./logs/2026-12-10.md)
- [2026-12-09](./logs/2026-12-09.md)
- [2026-12-08](./logs/2026-12-08.md)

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
