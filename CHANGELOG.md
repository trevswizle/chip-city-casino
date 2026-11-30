# Changelog

Version numbers follow `major.minor.patch`. Bump `APP_VERSION` in `index.html` and `VERSION` in `sw.js` together.

## 1.3.1
- Music pauses when you switch tabs or apps and resumes where it left off, instead of starting the song over.
- Cage on computers: header and card share one centered width, the card fits its contents instead of stretching to the screen height, and quick-add buttons sit in one row.

## 1.3.0
Computer layout (1024px and wider):
- Sidebar navigation on the left instead of the bottom tabs.
- The Floor uses the full width with more game tiles per row, and the welcome panel sits side by side.
- Game screens put the table on the left and the bet controls on the right, with the table filling the screen height.
- My casino gets a taller sky and bigger rooms. The cage card stays a comfortable width.
Phones and tablets in between keep their current layouts.

## 1.2.0
Developer tools now have a Cheats section with on/off switches:
- X-ray: a bar at the top of each game shows the next result (roulette number, wheel spin, dice roll, derby winner, slots spin, keno draw, baccarat hand, crash point, HiLo card, craps roll, blackjack next cards, video poker draw cards). Mines and Dragon tower bad tiles are outlined, the blackjack hole card and Hold'em bot cards are face up, and scratch card silver is see-through. The previewed result is the one that actually happens.
- Never lose: losing bets are refunded.
- Double winnings: every win pays twice the profit.
- Freeze job timers: shifts never run out of time.
- Turbo casino: My casino earns 60× faster.
Cheats only work while developer tools are on.

## 1.1.7
- Cyberpunk style plays Terminal Gambit and Secret agent plays Gambit at Midnight (both normalized to -18 LUFS).

## 1.1.6
- Wide screens (computers, tablets): the app sits in one centered 640px column, with the top bar and bottom tabs lined up to it. Bet boxes get their own row like on phones, the cage card fills the column, and My casino's roof matches the building width.

## 1.1.5
- Night club style plays Aces on the Floor (normalized to -18 LUFS).

## 1.1.4
- Medieval style plays Tavern After Dark (normalized to -18 LUFS).

## 1.1.3
- Modern style plays The Gilded Floor (normalized to -18 LUFS).

## 1.1.2
- Keno: every hit pays something for any number of picks (small hits pay back part of the bet). Overall return stays about 94%.

## 1.1.1
- Every game's bet box starts at 0.
- Dragon tower: tiles fill the table width and are much bigger to tap, show before you start (they collapsed to nothing on iPhone), and stay clear of rounded table corners. Compacts on short screens.
- HiLo and Street craps: messages are smaller and padded so rounded tables don't cut them off.
- Video poker is now called Poker.

## 1.1.0
New games:
- Dragon tower: climb 9 rows, pick a tile on each row, avoid the bad ones and cash out any time. Five difficulties (Easy to Master). Themed for every style: Dragon tower, Golden dragon, Neon tower, Dragon's keep, Party tower, Firewall, Laser vault, Ice dragon, Haunted tower, Beehive climb, Shark reef.
- HiLo: guess if the next card is higher or lower, the multiplier grows with each right guess, skip cards for free, cash out any time.
- Street craps: Pass line or Don't pass with real come-out and point rules, dice, point puck and roll history.
- Video poker: Jacks or better, solo (the old 5-card draw, back on the floor).
Fixes and changes:
- Keno always draws 10 of the 40 numbers no matter how many you pick. New payouts (about 94% return): 1 pick pays 3.8×, all 10 of 10 pays 20,000×. Draws are faster.
- Scratch cards: Reveal all no longer leaves an oversized silver layer over the card.
- Leaving Dragon tower or HiLo mid-game cashes you out; leaving craps on a point returns your bet; leaving video poker pays the hand you're holding.
- Video poker paytable compacts on short screens.

## 1.0.1
- After-hours jobs removed. The After hours section stays with a "Coming soon" card. Their 14 pieces of job gear were taken out of the Shop and refunded in full.
- Bartender: fixed the drink ticket covering the whole screen (Scratch cards had a style with the same name).
- Texas Hold'em: SB and BB markers on whoever posts the blinds, a "You post the small/big blind" message, and "Small blind · In: $1" under your cards.
- Cage cashier: chip numbers are centered on the chips again.

## 1.0.0
My casino is now passive, good-looking and customizable:
- Staff, trouble and rushing are removed (half of hiring costs refunded). Every game room pays into one vault, even with the app closed. The vault holds 8 hours.
- Vault panel at the top shows the amount, a fill bar, $/hr and when it fills up. The Collect button shows exactly what you'll get. Collecting flies coins into your cash and shows which rooms earned the most.
- Welcome back screen after 10+ minutes away shows what your casino earned.
- Income screen: $/hr, today, all time, bonuses and every room's earnings.
- Support rooms (suites, bar, security, buffet) add a % boost to every game room.
- Room combos: Happy hour (slots + bar on one floor), The Pit (two table games on one floor), Room service (suites + buffet on one floor).
- 5-star rating from room levels and variety. Each star adds +5% and unlocks rooms and rooftop features. Tap the Entrance to see your progress.
- Every room is drawn: slot machines with blinking lights, dealers and tables, a spinning roulette wheel, keno board, beds, bar shelves, buffet, security monitors. Guests wander inside. Level 2 adds wallpaper and sconces, level 3 adds gold trim and a chandelier.
- Sky follows your clock: dawn, day, sunset and a starry night with a moon and a glowing neon sign. People walk by on the street.
- Customize: wall and floor color for every room, 6 building styles, 6 sign colors, rooftop features (garden, giant dice, pool, billboard, helipad, gold crown).

## 0.9.0
My casino is all tower now:
- The old tile lobby floor and the penthouse are removed. Existing players get the lobby vault back in full plus half of what they spent on lobby items, the penthouse and its furniture and pets.
- No more Tower / Lobby / Penthouse tabs. My casino opens straight to the tower.
- Rooms take up half a floor each (the size the lobby and front desk were), so each floor holds 2 rooms. Merging is gone. Old rooms are converted: on each side of a floor the biggest room stays and the rest are refunded in full.
- Rooms are easier to tap: rounded cards with a border, name label, earnings and staff count, and a press effect. Every empty space shows "Build a room". Tap it to pick a room for that spot.
- The ground floor has the Front desk (hire staff) plus a space for one room.
- Rooms hold 4 staff. Room prices and earnings rebalanced for the bigger rooms.
- Rename button under the tower.

## 0.8.0
My casino is now a hotel tower, Fallout Shelter style:
- Side view of your tower: the Lobby (your old tile casino) and the Front desk are on the ground, the penthouse is on top, and there's an elevator up the middle.
- Build floors (6 room spaces each, up to 12 floors) and rooms: Slots hall, Hotel suites, Bar, Blackjack pit, Security office, Keno lounge, Buffet, Roulette room, Hold'em room, Baccarat salon.
- Build the same room next to itself to merge it (up to 3 wide). Merged rooms earn more. Rooms upgrade to level 3.
- Rooms fill with cash over time (trays hold 3 hours). Tap the coin bubble or Collect all.
- Guests come from hotel suites and gaming rooms need them. Bars and buffets keep guests happy. New room types unlock with more guests.
- Hire staff with Charm, Luck and Sharp. Assign them to rooms where their best stat counts. Staff level up as they work.
- Trouble happens: card counters, brawls, machine jams. Staff with Sharp handle it, security helps everywhere, or pay to sort it out.
- Rush a room for an instant payout, with a risk of trouble.

## 0.7.4
After-hours jobs eased to a middle ground between 0.5.5 and 0.5.6:
- Pickpocket: guests walk a bit slower, longer warnings, fewer surprise turns, bigger wallet target.
- Car parts: parts unscrew faster, progress slips back half as fast, fewer fake-outs and surprise turns.
- Smuggling: faster walk, longer gaps and warnings, fewer fake-outs and surprise turns.
- Fake chips: more time per round, flaws a bit easier to spot, three wrong tosses before you are caught.
- Card counting: fewer and slower cards, answer choices further apart, three wrong counts allowed.
- Slot hacking: shorter patterns, slower playback.
- Safe cracking: 75 seconds, calmer meter, one mistake allowed per safe.

## 0.7.3
- Fix: winning when everyone folds no longer shows a hand name left over from the previous hand.
- Poker renamed to Texas Hold'em on the floor.
- New chip look everywhere: striped edge spots, inner ring, gloss and a thick edge.

## 0.7.2
- Classy style now plays the new Classy casino theme track (normalized to -18 LUFS).

## 0.7.1
- Recorded music support: styles can play a track from the music/ folder (looped seamlessly, fades in, follows the music volume slider). Falls back to the built-in music if a file is missing.
- Classic style now plays "Classic casino theme". The file was trimmed of its silent start and end so it loops cleanly and normalized from -7.9 to -18 LUFS (peak -10 dBFS) so it sits at the same level as the other music instead of blasting.

## 0.7.0
- Music overhaul: chiptune voices replaced by modeled acoustic instruments with a reverb hall. Piano (additive strings with hammer), upright and electric bass, guitar, lute, harp, ukulele, harpsichord and pizzicato (plucked-string models), bowed strings, cello, horn, flute, clarinet, fiddle, pipe organ, muted trumpet, glockenspiel, celesta, vibraphone, steel pan, sleigh bells, and real-sounding drums (ride, brushes, hats, snare, clap, timpani, frame drum, congas, shaker, tambourine, woodblock).
  - Classic: swing jazz trio (walking bass, ride and brushes, piano comping and solo).
  - Classy: candlelit orchestra (strings, cello, harp, flute and horn, timpani).
  - Modern: pop band (drums, bass, piano, muted guitar, catchy hook).
  - Medieval: tavern band (lute, fiddle, recorder, frame drum, tambourine).
  - Night club: house (piano stabs, four-on-the-floor), Cyberpunk: synthwave, Secret agent: spy jazz combo (surf guitar, upright bass, vibes, muted trumpet), Winter: carols on glockenspiel and celesta with sleigh bells, Spooky: pipe organ waltz with harpsichord, Spring: pizzicato strings with flute and harp, Summer: steel drums with ukulele and congas.
  - Instrument sounds are built in the background so music starts smoothly.
- 16 new pieces of job gear: a second upgrade for every day and after-hours job, plus Comfy work shoes, Getaway sneakers and a Gold wristwatch for all jobs.
- Strike marks drawn as centered icons.

## 0.6.3
- Land and Floors: brush size picker (1×1, 2×2, 3×3). Land shows the tile count and total price before you tap.
- Walls, made for phones: new Draw a room tool. Drag from one corner tile to the other; walls go around the box and a door frame is added at the front if it has none. A live preview shows the size and cost. Door frame and Remove now snap to the closest wall around the tile you tap.
- Ready-made rooms removed. The Rooms tab is now a guide listing each room type, what it needs, its bonus, and how many you've built; tapping one jumps to Draw a room.
- Dining table redrawn: four chairs with backrests and legs, table legs, plates and a flower centerpiece.

## 0.6.2
- My casino: Move entrance tool in the Land tab. Tap any empty tile on the front or right edge; guests spawn there and the red carpet and posts follow it.
- Dev tools: +$1,000,000,000 cash button.

## 0.6.1
- Land: new Sell land tool (empty edge tiles, half price back; can't cut the casino in two or sell the entrance).
- Menu: Start fresh (casino back to an empty 6×6, items and extra land sold at half) and Clear the penthouse.
- Walls: taller, thinner walls with baseboard, trim and posts at the ends, so hallways read as real walls; door frames have a gold threshold. New see-through walls button (under zoom) lowers all inside walls so you can see in.
- Rugs can't be stacked on top of each other (furniture can still sit on a rug).
- Rotated TV, aquarium (fish now swim along the tank), DJ booth, pool table, kitchen counter and bench draw correctly.
- The casino name sign is drawn right after the back walls, so machines along the back wall sit in front of it.

## 0.6.0 — My casino overhaul
- Tile world: casinos convert to a 24×24 lot with your current floor in the middle. Buy land one tile at a time in any direction (price rises slowly per tile).
- Floors: paint tiles with carpets, marble, hardwood, restroom tile, an animated dance floor, VIP gold carpet or black velvet. Nicer floors add a little income.
- Walls and door frames: build low walls between tiles and add door frames for hallways and rooms. Guests walk through doors, not walls. Remove refunds half.
- Rooms: any walled-off area with a door becomes a room when it has the right items (restroom stall, cashier cage, bar, DJ booth + dance floor, or VIP carpet + a game). Rooms add income bonuses; the VIP lounge boosts games inside by 25%. Labels show on the floor while building.
- Ready-made rooms: Restroom, Cashier room, Bar lounge, Night club and VIP lounge drop in with floors, walls, a door and items (10% cheaper than building by hand).
- New casino items: slot bank, money wheel, poker table, vending machine, restroom stall, sink, lounge sofa, speaker, DJ booth, show stage, flower planter, velvet rope, bench, marble column, aquarium.
- Penthouse: a second floor you can buy ($15,000) once you own the casino. Decorate it with furniture (sofa, TV, bed, kitchen, dining table, rug, bookshelf, fridge), fun stuff (arcade, pool table, grand piano, hot tub, home slot machine) and pets (dog, cat, bunny roam around; parrot on a perch). City-view windows. Just for fun.
- Back wall paintings and windows removed from the casino; the name sign stays on the longest back wall.
- Two-finger drag moves the view while a build tool is active.

## 0.5.7
- Leaving a gambling game never costs you: Poker returns what you put into the current hand along with your stack (no more 'fold and lose' prompt); Mines and Frog hop cash out at the current multiplier (or return the bet if you hadn't started); Rocket already cashed out; spinning games still finish and pay.
- Jobs keep the confirm-and-warn prompt: quitting a shift early pays nothing.

## 0.5.6
After-hours jobs are much harder:
- Pickpocket: you must tap the wallet itself, guests move faster, warnings are shorter, and about 1 in 3 guests sometimes turns with no warning.
- Car parts: parts take about 70% longer to unscrew, progress slips back when you let go, the camera turns more often and sometimes without warning or with fake-outs.
- Smuggling: you walk slower, the guard turns more often with shorter warnings, fake-outs and occasional sudden turns.
- Fake chips: six chips per round, subtler flaws (7 vs 8 edge stripes, slightly off colors), less time, and two wrong tosses gets you caught. Pay $10 per fake.
- Card counting: more cards, faster flashes, answer choices closer together, and the pit boss throws you out after 2 wrong counts.
- Slot hacking: six wires, longer patterns, faster playback.
- Safe cracking: each number must be dialed in the right direction (right, left, right), the listen meter is jumpy and peaks near the number, one wrong number trips the alarm, and the shift is 60 seconds.

## 0.5.5
- Keno reworked so fewer picks pay more: four numbers are drawn instead of ten. 1 pick pays 10× on a hit; 2 picks pay 3× / 50×; 3 picks 1.8× / 18× / 250×; 4 picks up to 1,000×. With more picks you hit more often (even 1 hit pays) but for less. Return stays about 92–100%.
- Draw is slower (one ball every 0.45s) with a win sound on each hit.

## 0.5.4
- Strikes are tracked per after-hours job. Each job card shows its own three marks, and the fine only hits on the third strike at that same job. Old shared strikes were cleared.

## 0.5.3
- Text selection and the long-press callout are now blocked on every element (not just buttons and job screens), fixing the highlight and Copy menu when holding items in My casino.

## 0.5.2
- Jobs: leaving a shift before the timer ends pays nothing. Tapping back or any tab mid-shift asks to confirm first. Quitting an after-hours job is not a strike.
- After-hours jobs no longer need 15 day shifts to unlock.

## 0.5.1
- Long-pressing buttons no longer selects or highlights text or opens the iOS callout menu (Car parts, Smuggling and any hold controls). Text inputs still work.

## 0.5.0
- After-hours jobs (unlock after 15 day shifts): Pickpocket, Car parts, Smuggling, Fake chips, Card counting, Slot hacking, Safe cracking. Each is its own mini-game and pays 2 to 3 times more than day jobs.
- Strike system: getting caught ends the shift with no pay and adds a strike. The third strike charges that job's fine and resets strikes. Fines can push your cash below zero.
- Debt: negative cash shows in red. You can't buy chips or Shop items until it's paid; all shift pay and chip cash-outs go to the debt first.
- Seven new pieces of job gear (+25% pay) for the after-hours jobs.
- Dev tools: unlock after-hours jobs; clear strikes and debt.

## 0.4.4
- Money wheel: the selected multiplier is filled with its own wheel color and outlined in white, instead of a gold border that hid the color.

## 0.4.3
- Keno: a multiplier box for every hit count (0 to your picks) under the board. The box for your current hits lights up as numbers are drawn, then turns green (win) or red (no pay).
- Keno: tap a box to see what it pays and its chance; the line under the row shows the top prize for your pick count.
- Keno: pick up to 10 numbers (was 6); pay tables for 7 to 10 picks added.
- Keno: corner numbers no longer clipped by the table edge.

## 0.4.2
- Mines: Multiplier, Next gem and You win moved down above the Cash out button during a round; the empty space under the button is gone.
- Mines: bigger tile board.

## 0.4.1
- My casino income cut by another 10× (100× lower than 0.3.0). Jobs are the main early income; the casino is a long-term investment.
- Casino earnings shown per hour instead of per minute.
- Poker amounts drop .00 on whole dollars.
- Dice icon redrawn so the dice don't overlap.

## 0.4.0
- Poker reworked as Texas Hold'em against three computer players.
- Five tables with different buy-ins and blinds: Penny lounge ($20), Main floor ($100), High stakes ($1,000), Whale room ($10,000), Legends table ($100,000).
- Two hole cards, then the flop (3), turn (1) and river (1) with a betting round each. Fold, check, call, or raise (min, half pot, pot, all in).
- Side pots, split pots and showdowns; your best hand is named as the cards come out.
- Poker hands chart from royal flush down to high card.
- Leaving the table cashes your stack back into chips and records the session in your stats.

## 0.3.1
- My casino earns 10 times slower (every game item's income cut to a tenth).

## 0.3.0
- New games: Baccarat, Keno, Money wheel and Scratch cards.
- Coming soon list: VIP high-limit room, bigger casino, credit line, after-hours jobs, jail, more tables.
- Header drops cents on amounts of 1,000 or more so everything fits.

## 0.2.1
- Header cash and chip counts fit and stay centered; big amounts drop the cents.
- Style icons centered in the Shop.
- My casino: removed a screen twitch (background effects pause there).
- My casino: dragged items land just above your finger so your thumb doesn't hide the spot.
- Big goals moved to Coming soon; anything already bought was refunded.

## 0.2.0
- New game: Derby. Pick one of four horses; long shots pay more.
- Casino styles moved to the Shop. Classic is free; the others unlock with cash.
- New styles: Cyberpunk, Secret agent, Winter holiday, Spooky night, Spring bloom, Summer beach.
- Every style has its own chips (gold coins in Medieval), crash ride, Plinko ball, music and background effects.
- Out of chips in a game? Buy at the Cage and you go right back to the game.
- Header reads "Double Down Casino".
- Long casino names now fit the wall in My casino.
- Start over moved out of Settings into developer tools.
- Developer tools: tap the version line in Settings 5 times.

## 0.1.0 · First numbered release

- Renamed to Double Down Casino, with a new DD chip app icon
- Installable phone app that works offline (GitHub Pages + service worker)
- Games: Blackjack, Mines, Rocket crash, Plinko, Frog hop, Roulette, Slots, Dice (Poker out of order)
- Cage, six jobs, Shop, five styles with their own music, and My casino tycoon mode
- In-game number pad and keyboard; no page zoom or blur while tapping fast
