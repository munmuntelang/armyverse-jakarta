# ARMYVERSE – Jakarta Concert Edition

Unofficial, fan-made mobile companion for BTS WORLD TOUR 'ARIRANG' at Gelora Bung Karno (GBK) Main Stadium, Jakarta, on 26, 27 and 29 December 2026. Made by Munmun from India. Not affiliated with BTS, HYBE, BIGHIT MUSIC, iMe Indonesia, Tiket.com or Weverse.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app (HTML, CSS, JavaScript) |
| `manifest.json` | Install settings (name, colours, icons) |
| `sw.js` | Service worker for offline use (cache `jktkit-v1-2026-12-23`) |
| `icons/` | 192, 512, maskable 512 and Apple touch icons |

## Deploy as a NEW Vercel project (so KL stays untouched)

1. On GitHub, create a new repository, for example `armyverse-jakarta`.
2. Upload `index.html`, `manifest.json`, `sw.js`, and the `icons` folder to the repository root.
3. On Vercel: Add New → Project → import that repository → Deploy (no build settings needed).
4. In the new project, open **Analytics** and **Speed Insights** and click Enable. The scripts are already in `index.html`.

## Updating later

Edit `index.html`, then change `VERSION` in `sw.js` (for example `jktkit-v2-2026-12-26`). If you skip this, phones keep showing the old saved copy.

Places most likely to need updates: the show-day timings (`TL` in the script), the wristband exchange table (`#exTbl`), the merch cards (`#s-merch`), and the "Last checked" date in `#c-legend`.

## What's in it

Home (countdown + day picker + search with suggestions), Checklist (per show day), Guide (Lightstick, What to carry, Merch, Get there, Get home), Tickets (numbers + photo/PDF of the e-voucher, saved on the phone only) and Outfit inspo. Each tip carries an Official / Reported / Tip / Check tag.

## Honest limits

- Most Jakarta rules come from Indonesian media quoting the promoter, because the promoter's Instagram posts weren't readable. Tags in the app say which is which.
- Not found anywhere: bag size in cm, lockers, power-bank limits, gate-by-category map, parking and road closures, exact late-night transit hours, forecast for the show days.
