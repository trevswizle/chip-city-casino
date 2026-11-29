# Double Down Casino

A play-money casino app for your phone. No real money, ever.

- **Games:** Blackjack, Mines, Rocket crash, Plinko, Frog hop, Roulette, Slots and Dice (Poker is out of order while it gets reworked)
- **Cage:** swap cash and chips 1 to 1
- **Jobs:** cage cashier, blackjack dealer, bartender, dishwasher, valet and security mini-games that pay cash
- **Shop:** card backs, table felt, chip colors, profile frames, titles, job gear and big goals
- **My casino:** buy and build your own isometric casino that earns money while you're away
- **Five styles:** Classic, Classy, Modern, Medieval and Night club, each with its own cards, tables and music

## Put it on your phone

1. Open the GitHub Pages link for this repo in **Safari** on your iPhone.
2. Tap **Share**, then **Add to Home Screen**.
3. Open Double Down from your home screen. It runs full screen and works offline after the first visit.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: layout, styles and game code |
| `manifest.webmanifest` | App name, icon and colors for installing on a phone |
| `sw.js` | Service worker that saves the app for offline play |
| `icons/` | App icons |

## Making changes

Edit `index.html`, then bump `VERSION` in `sw.js` (for example `chipcity-v2`) so installed copies pick up the update. Progress is saved in the browser on each device.
