# Everett Games

Everett's game console: a cartridge picker for all the games Everett has dreamed up.
Tap a cartridge once to hear its name, then tap it again (or press ▶). The game plays
right on the console's screen; the orange eject button takes you back to the cartridges.
A link like `.../EverettGames/#megamax` boots straight into a game.

**Play:** https://linglab.org/everettgames/

## Cartridges

| Game | Where it lives |
| --- | --- |
| MegaMax | `games/megamax/` (this repo) |
| Math Buddies | `games/learn/?s=math` (this repo) |
| Letter Land | `games/learn/?s=read` (this repo) |
| Brick Ninja | [samuelling/Brick-Ninja](https://github.com/samuelling/Brick-Ninja) |
| Toilet Goalie | [samuelling/toilet-goalie](https://github.com/samuelling/toilet-goalie) |
| Slapanimal | [samuelling/Slapanimal](https://github.com/samuelling/Slapanimal) |
| Snowman Dash | [samuelling/snowmandash](https://github.com/samuelling/snowmandash) |
| Stack Pals | `games/stackpals/` (this repo) |
| Puff Castle | `games/puffcastle/` (this repo) |
| Sneaky Santa | `games/sneakysanta/` (this repo) |
| Chip's Candy Run | coming soon |
| Animal Journey | coming soon |

To add a game, add one line to the `GAMES` list near the bottom of `index.html`
(a folder in this repo or a link to another repo's GitHub Pages site).

## MegaMax

Everett's arena fighting game.

- **New (Dec 2026): 8 more fighters** to unlock (36 total): Robo the robot, Sparkle the unicorn, Kai the ninja,
  Ribbit the frog, Yeti, Shelly the turtle, Bam the panda and Flurry the snowman; plus 4 more buddies on Buddy
  Island (Zing, Rumble, Nimbus, Blinky).
- **New: power-up boxes.** From level 2, a glowing box drops into the ring every 10 seconds or so. Grab it first:
  ❤️ health back, 🍄 GROW (bigger + harder hits for 8 s), ⚡ SPEED (8 s, with a speed trail), 🛡 SHIELD
  (a bubble that blocks the next 3 hits). The bad guy can grab them too!
- **New: five arenas** that change every level: night stadium, jungle, snow, volcano, beach.

- **Arena.** Fight in a round arena. Beat a fighter and they join your team (28 fighters).
- **Levels.** Every win is a new level, and every level the bad guys get tougher:
  bigger, smarter, faster, with more health and harder hits (and a red glow that gets
  angrier). Every 5th level is a **boss** with a crown: Jack, Magma, Bonez, Sir Clank, Drako.
- **Buddy Island.** Only buddies live here (14 kinds), no enemies. Find one hiding in the bushes
  or chase one down. Catching it makes your fighter **bigger** (up to 4 sizes), and
  the buddy becomes your partner, nipping at the other fighter during matches.
- **Psychic (Everett's rule).** If your buddy has the same element as your fighter (a
  "double", like Sprout + Mossy = double leaf), you get psychic powers. You get a purple aura,
  about 35% harder hits, 15% more health, a faster MEGAMAX meter, and homing psychic orbs
  instead of your normal power shot. MEGAMAX becomes PSYCHIC MEGAMAX with 10 blasts
  instead of 7. Buddy Island always has at least one buddy that matches your fighter, and
  it shimmers purple. Bad guys can get doubles too.
- **MEGAMAX skill.** Landing hits fills the meter. When it's full, your buddy goes
  giant and blasts the other fighter.
- **Be the fighter or be the Coach.** In Coach mode the fighter fights on their own,
  and you tap the calls: Punch, Power, Dodge, Cheer (fills the MEGAMAX meter) and MEGAMAX.

Opponents get bigger as you win, so you'll need Buddy Island to keep up.

**Controls.** On a touchscreen you get a joystick plus big buttons. On a keyboard:
arrows/WASD move, J punch, K power, Space jump, L MEGAMAX, H cheer (Coach), M mute.

Progress saves in the browser. Everything is drawn in code and all sounds are
synthesized, so there are no image or audio files.

## Math Buddies & Letter Land

Learning games that use the MegaMax buddies. Everything is spoken aloud, so no reading
is needed to play. Each round is 8 questions, and each finished round earns a buddy
sticker for the shared sticker book.

- **Math Buddies:** counting (tap to count), more/fewer, shapes, what comes next,
  adding and taking away with buddies, make 10, teen numbers, then Grade 1–3 skills
  (missing addends, place value, comparing numbers, clocks, halves/fourths, adding and
  subtracting within 100, skip counting, coins, even/odd, arrays, multiplication, division,
  fractions, rounding, area).
- **Letter Land:** balloon-pop letters, big/little letters, beginning sounds (munch the
  cookie), rhymes, clapping syllables, sight words, reading CVC words, spelling with letter
  tiles, missing vowels, then sh/ch/th, blends, silent-e, vowel teams, fill-in-the-blank
  sentences, opposites, compound words, short stories with questions, prefixes and suffixes.

**Grown-up setup.** The first time the console opens on a device, it asks a grown-up for
the child's birthday. It works out the grade (turning 5 by Sept 1 means Kindergarten that
year), and the grown-up can correct it. Only the resulting Kindergarten school year is
saved, in this browser on this device. The birthday is not kept, it is never sent
anywhere, and it is used only to set where the learning games start. Hold the ⚙︎ on the
console for 2 s to change or erase it. If setup is skipped, the games assume Kindergarten
in 2026–27.

**Difficulty = calendar + staircase.**
- **Calendar:** the Kindergarten year comes from the grown-up setup (2026–27 for Everett). Each September 1 starts a new
  grade, and within a year the level rises about one step a month (10 steps per grade).
- **Staircase:** a transformed 3-down/1-up rule on first-try answers. Three right in a row
  makes it one step harder, and any miss makes it one step easier, which settles at about
  79% correct. Step size shrinks after reversals. It starts at early-K (level 0.5).
- **Grown-ups panel:** hold the little gear on the title screen for 1.5 s. It shows the
  grade, levels, accuracy per skill and the staircase state, and lets you shift a grade
  up or down.

## MegaMax adaptive difficulty

Fight results run a 2-down/1-up staircase that settles around a 71% win rate. Winning
with more than 70% health left counts as an instant step up, and losing badly takes an
extra step down. It changes the bad guy's smarts, health, damage, speed and fireball
rate. Level numbers, bosses and unlocks stay the same.

## Stack Pals

A falling-block puzzle (Tetris family) built for 5–6 year olds, with a mastery ladder.

- **12 levels.** It starts with single blocks and dominoes on a 5-wide board, adds 3-block pieces, then the
  real Tetris pieces one family at a time (O and I, then T, then L/J, then S/Z) while the board widens to 9.
  Levels 7 and 10 are **dig** levels: grey stones with holes to clear out.
- **Help that fades out.** A dotted shadow always shows where the piece will land. The next piece is shown.
  Pieces come from a shuffled bag, so the one you need is never far away. Falling starts slow and speeds up
  gently as you clear lines.
- **No game over.** If the stack reaches the top, a friendly cloud sweeps the top away. It costs a star and
  slows the level down a little, so the star count is the mastery signal: 3 stars = no help needed.
- **Controls.** Big ◀ ▶ buttons (hold to keep sliding), orange = turn, green = drop. On the board: drag
  sideways to slide, tap to turn, flick down to drop. Keyboard: arrows, ↑ turn, ↓ faster, Space drop.
  Home and sound must be held, so stray taps don't quit.
- **Teaching mode.** On levels 1–3 a glowing spot shows where the piece should go and a hand taps the button
  to press next (turn, slide, then drop). On levels 1–2 pieces wait at the top until dropped, so there's no
  rush while learning. Landing in the glowing spot plays a chime. On later levels, tap the lightbulb to turn it on.
- Progress is saved on the device under `stackpals-v1`.

## Puff Castle

Everett's mash-up of Puffies, Crossy Road Castle and Monument Valley.

- A puffball climbs a castle tower one floor at a time (12 floors). Tap a spot and it walks there.
- Each floor is a path puzzle: **puffy stickers** go into matching shape gaps in the path (drag from the tray),
  **sliding bridges**, **turning bridges** and **lifts** move when you tap their knob. Each knob is the same
  color as the part it moves.
- Every floor won adds a puffy critter sticker to the sticker book. No falling, no timers, no reading. If he's
  stuck for a while, the knobs and sticker tray gently pulse.
- Progress is saved on the device under `puffcastle-v1`.

## Sneaky Santa

Everett's idea: you're Santa, you slide down chimneys and sneak the presents out. Pixel-art style.

- Pick a night (1–5), tap a house, and Santa's sleigh flies to its chimney. Down he goes!
- Tiptoe with the arrows, jump onto the table and shelf, and touch presents to put them in your sack.
- Somebody's asleep: a dog, a kid on the couch, or Grandpa in his armchair. When they start to stir, a yellow
  hand flashes; when they're awake, the hand goes red and you **freeze** (red light, green light).
  Move while they're awake and they shout "HEY!" and Santa zooms back up the chimney (he keeps what he grabbed).
- Squeaky rubber ducks on the floor wake everyone up, so hop over them.
- Walk back into the fireplace to leave. Stars per house for how many presents you got; nights unlock in order.
- Progress is saved on the device under `sneakysanta-v1`.

