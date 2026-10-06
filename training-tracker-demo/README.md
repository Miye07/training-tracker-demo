# Training Tracker (demo)

A mobile-first React web app for strength training. It logs sessions, adjusts each exercise's next target from logged effort (RPE) and pain scores, flags plateaus and warning trends, and projects when each lift will reach its goal.

**This is a demo build.** It generates realistic sample data for a fictional athlete on load and keeps everything in memory, so nothing is saved and you can click around freely. Use **Reset demo** to start again.

## Features

- **Auto-adjusting targets:** each exercise's next weight goes up, holds or drops based on last session's average RPE, with a pain gate that overrides everything.
- **Estimated one-rep max (e1RM):** Epley formula adjusted for reps in reserve.
- **Coach engine:** rule-based checks for plateaus (4+ weeks flat), rising pain, missed sessions and bodyweight trend.
- **Goal projections:** least-squares linear regression on e1RM over time.
- **Session debrief:** tonnage vs last session, PR detection, red and green flags.
- **Charts:** e1RM per lift, weekly tonnage, RPE, pain and bodyweight (Recharts).
- **Data safety:** debounced saves, rolling backups, JSON export and import.

## Tech

React 18 (hooks) · Recharts · Vite · deployed on Vercel

## Run locally

```bash
npm install
npm run dev
```
