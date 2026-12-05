# AgroKhata — অ্যাগ্রোখাতা (frontend prototype)

Credit, batch and return control for agro distributors. Built from the Aethermind 2026 pitch.
All shops, batches and amounts are **dummy data**; the demo date is fixed to 5 Dec 2026.

## Run

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build in dist/
```

Demo delivery code on the dispatch screen: **4821**.

## Screens

| Route | Screen | What it shows |
|---|---|---|
| `#home` | Dashboard | Total baki, overdue share, stock at expiry risk, baki vs limit per shop, alerts, activity |
| `#dispatch` | মাল দিন | Trust score with Bangla reason, simulated OCR label scan, ship-older-batch warning, limit block + partial order + owner override, one-time delivery code |
| `#pay` | টাকা জমা | New baki and the SMS receipt the shop gets on a basic phone |
| `#return` | ফেরত | Sold-to-this-shop, expiry and quantity checks → accept / reject / send to owner |
| `#batch` | ব্যাচ পাসপোর্ট | Expiry, shelf life left, every shop that received the batch |
| `#expiry` | এক্সপায়ারি রেসকিউ | Batches ranked by days left vs sales pace, value at risk |
| `#shops` | দোকান | Search and filter shops by green / yellow / red |

## Structure

```
src/
├── App.jsx              app shell, navigation (hash routes), shared state
├── main.jsx             entry, imports styles
├── components/          Icon, Pill, Bar, Field, FarmScene (SVG illustration), PhonePreview
├── pages/               Dashboard, Dispatch, Payment, ReturnCheck, BatchPassport, ExpiryRescue, Shops
├── hooks/useToast.js    self-clearing status message
├── utils/
│   ├── format.js        Bangla digits, taka formatting, day maths
│   ├── scoring.js       trust score rules, expiry risk
│   └── mockData.js      dummy shops, batches, activity log
├── styles/              base (tokens, shell), components, dashboard, forms, records
└── assets/logo.svg
```

## Notes

- State lives in memory: changes reset on reload. Swap `utils/mockData.js` for API calls (planned stack: Node.js + PostgreSQL).
- Trust score rules (`utils/scoring.js`): red if overdue > 45 days or baki over limit; yellow if overdue > 15 days or over 80% of limit; otherwise green.
- Light and dark themes follow the system setting.
- Assets: the farm illustration and icons are original inline SVG; font is Hind Siliguri from Google Fonts (OFL).
