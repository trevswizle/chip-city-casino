# Double Down Casino

A play-money casino app for your phone. No real money, ever.

## Play it

**[Play Double Down Casino](https://claude.ai/artifact/VYbUj72os83v9LsTiVHcwM)**

That's the Claude artifact, always on the latest version. It opens for anyone it's been shared with from Claude. If GitHub Pages is turned on for this repo, it also runs at https://trevswizle.github.io/chip-city-casino/.

## What's inside

- **Games:** Blackjack, Texas Hold'em, Poker (video poker), Mines, Rocket crash, Plinko, Frog hop, Roulette, Slots, Dice, Derby, Baccarat, Keno, Money wheel, Scratch cards, Dragon tower, HiLo and Street craps
- **Cage:** swap cash and chips 1 to 1
- **Jobs:** cage cashier, blackjack dealer, bartender, dishwasher, valet and security mini-games that pay cash (after-hours jobs coming soon)
- **Shop:** styles, card backs, table felt, chip colors, profile frames, titles and job gear
- **My casino:** a hotel tower you build floor by floor that earns money on its own, with room combos, a 5-star rating and full customization
- **Styles:** Classic, Classy, Modern, Medieval, Night club, Cyberpunk, Secret agent and four seasonal styles, each with its own look and music

## Put it on your phone

1. Open the game link above in **Safari** on your iPhone.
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

Edit `index.html`, then bump `APP_VERSION` in `index.html` and `VERSION` in `sw.js` to the same number (for example `0.1.1`) and add a line to `CHANGELOG.md`. Installed copies pick up the update on their next launch. Progress is saved in the browser on each device.

## Music tracks

Drop an mp3 in `music/` and add it to `TRACKS` in `index.html` (for example `club:{url:'music/club.mp3',name:'Night club theme',gain:1}`).
Normalize it first so it isn't too loud: `ffmpeg -i in.mp3 -af loudnorm=I=-18:TP=-2:LRA=7 -b:a 128k music/club.mp3`.
Styles without a track use the built-in music.
