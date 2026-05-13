# Boolean Builder — Capital Markets Recruitment

A standalone single-page tool for building boolean search strings for capital markets tech recruitment.

## Features

- **3-step wizard**: Technology → Asset Class → eTrading Workflow
- **4 tech stacks**: Core Java (with ZeroGC / low-GC depth), C++, Platform/DevOps, UI/Frontend
- **8 asset classes**: Equities, eFX, Fixed Income, Commodities, Crypto/DeFi, Derivatives, Rates/IRD, Credit
- **7 eTrading workflows**: Pricing, RFQ/OMS, Risk/PnL, Execution/SOR, Post-Trade, Market Making, Aggregation
- Tight / Balanced / Broad strictness modes
- Save strings to localStorage
- Copy to clipboard
- Fully offline — no dependencies, no build step

## Deploy

### Vercel (recommended)

```bash
npm i -g vercel
vercel --prod
```

### Netlify drag-and-drop

Drop the folder at [app.netlify.com/drop](https://app.netlify.com/drop)

### GitHub Pages

```bash
git checkout -b gh-pages
git push origin gh-pages
```
Then enable Pages in repo Settings → Pages → Branch: `gh-pages`.

## Development

No build step required. Open `index.html` directly in a browser, or serve locally:

```bash
npx serve .
# or
python3 -m http.server 8080
```

## Stack

Pure HTML/CSS/JS — zero dependencies, zero frameworks, zero build tooling.
Font loaded from Google Fonts (requires internet on first load; cached thereafter).
