# ONE LIFE · Become the GOAT

**Start small. Stay consistent. Reach the summit.**
*Küçük başla. İstikrarlı ol. Zirveye ulaş.*

A habit app for personal growth, built as an offline PWA (no build step, no server, data stays on the device).

## How it works
- **8 areas:** 📝 plan, 📚 reading, 🏃 movement, 🧘 meditation, 🌙 journal, 📵 digital balance, 🧠 new skill, 🎯 deep focus.
- **Duolingo-style path:** you start with 3 small habits, and each section unlocks one new area while durations grow slowly.

| Section | Days | New |
|---|---|---|
| 1 Küçük başla | 1–7 | plan 5, reading 10, movement 10 |
| 2 Sakin zihin | 8–14 | meditation |
| 3 Kendini tanı | 15–21 | journal → **Level 2: Genç dağ keçisi** |
| 4 Dijital denge | 22–35 | phone-free time |
| 5 Yeni beceri | 36–49 | new skill |
| 6 Derin odak | 50–66 | deep focus → **Level 3: GOAT** |
| 7 Zirve | 67–100 | full program (30/30/20/10/30/45/5/5 min) |

- **Tempo:** Hafif (×0.6), Dengeli (×1), İddialı (×1.25). Plan and journal durations stay the same in every tempo.
- **A day is complete** once ~75% of its tasks are done (all tasks while there are 3 or fewer). The path advances by completed days, not calendar days, so a missed day only resets the streak.
- **Movement** counts toward a weekly WHO ring of 150–300 min.
- **Life Coins (LC)** are earned from tasks, days, chests, sections and levels, and can buy 🛡️ streak shields that protect a missed day automatically.
- Each task has a timer and a proof/note field. Data can be exported and imported as JSON.

## Deploy on GitHub Pages
```bash
git init && git add . && git commit -m "ONE LIFE v1"
git branch -M main
git remote add origin https://github.com/mechkutlu1/one-life.git
git push -u origin main
```
Then go to Settings → Pages → Deploy from branch `main` / root. The app will be at `https://mechkutlu1.github.io/one-life/`.

Files: `index.html` (whole app), `sw.js` (offline), `manifest.webmanifest`, `icons/`.
