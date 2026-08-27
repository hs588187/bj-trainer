# Blackjack Trainer — install on iPhone

Five files. They must all sit in the **same folder** on a web server.

## Put it online (5 minutes, free)

**GitHub Pages**
1. Create a new public repo, e.g. `bj-trainer`.
2. Upload all five files to the repo root (drag and drop works — "Add file → Upload files").
3. Settings → Pages → Source: `Deploy from a branch`, branch `main`, folder `/ (root)`. Save.
4. Wait ~1 minute. Your URL is `https://<your-username>.github.io/bj-trainer/`.

HTTPS is required — the offline service worker will not register over plain HTTP.
`file://` will not work either, so you cannot just open index.html from Files.

## Install on the phone

1. Open the URL in **Safari** (not Chrome — only Safari can install to the home screen on iOS).
2. Share button → **Add to Home Screen** → Add.
3. Launch from the icon. It opens full screen with no browser chrome, and works with
   airplane mode on after the first launch.

## Files

| file | what it is |
|---|---|
| `index.html` | the whole app — engine, UI, and both strategy tables, no external dependencies |
| `manifest.webmanifest` | name, icon and full-screen behaviour for the installed app |
| `sw.js` | service worker; caches everything so it runs offline |
| `icon-180.png` | home screen icon on iOS |
| `icon-192.png` / `icon-512.png` | icons for Android and the manifest |

## Updating it later

Bump `CACHE = 'bj-trainer-v1'` in `sw.js` to `v2` when you change `index.html`,
otherwise the phone keeps serving the cached old version.

## Rules modelled

8 decks · dealer hits soft 17 · dealer peeks · no surrender · blackjack pays 3:2 ·
split to 4 hands · split aces get one card and cannot be re-split.

**Standard** — double on any two cards, double after split. House edge ≈ 0.6%.

**Free Bet** — free double on hard 9/10/11, free split on any pair except tens,
and Push 22 (a dealer 22 pushes against everything except a player blackjack).
House edge ≈ 1.04%.

Strategy tables were solved by combinatorial analysis for these exact rules rather
than copied from a chart, then verified by 3 million simulated hands of self-play:
0.70% ± 0.13 (standard) and 1.01% ± 0.12 (Free Bet), both matching published figures.

Free Bet mode carries two separate charts. After a free split, the second hand is
the house's money: a loss costs you nothing but a push pays nothing either, so that
hand plays to maximise the chance of winning rather than the average result. It is
marked HOUSE BET on screen.
