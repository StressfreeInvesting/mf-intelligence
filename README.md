# MF Intelligence v6

Smart Money Tracking · F&O Signal Scoring · Paper Trading for Indian Equity Markets.

## Deploy to Vercel

### Option 1: One-click (easiest)
1. Push this folder to a GitHub repo
2. Go to [vercel.com](https://vercel.com)
3. Click "Import Project" → select your repo
4. Vercel auto-detects it as a static site
5. Click "Deploy" — done!

### Option 2: Vercel CLI
```bash
npm i -g vercel
cd mf-intelligence
vercel
```
Follow the prompts. Choose "No" for framework, and set output directory to `public`.

### Option 3: Drag & Drop
1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the `public` folder directly into the browser
3. Done!

## Features
- 8 tabs: Home, Smart Money, Most Held, MF Score, F&O Signals, Combined Score, Paper Trading, SIP Calculator
- Weighted decimal scoring (no ties)
- FOVOLT CSV auto-parsing from NSE
- Paper trading with P&L tracking
- All data persisted in localStorage
- Mobile-first dark theme

## Data Sources
- MF Holdings: SEBI monthly disclosures (embedded)
- Live NAV: mfapi.in (free, no auth)
- F&O Data: NSE FOVOLT CSV (user uploads)
