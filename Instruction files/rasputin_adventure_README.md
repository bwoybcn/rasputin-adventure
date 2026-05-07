# The Quest for Rasputin — Project README

A picture-book text adventure for a 6–7 year old, themed around the song *Rasputin* by Boney M. All adult themes scrubbed; the song's iconic lyric knowledge becomes the player's superpower.

## Files in this project

| File | Purpose |
|---|---|
| `rasputin_adventure_image_prompts.md` | Nine Nano Banana prompts (style-locked, character-locked) |
| `rasputin_adventure_script.md` | Full narrative script — readable on its own for review |
| `rasputin_adventure.html` | The playable game (single self-contained file) |
| `rasputin_adventure_README.md` | This file |

## To play right now

Open `rasputin_adventure.html` in any modern browser. The game is fully playable with styled placeholder images — no setup needed.

## To add the real images

1. Generate the nine images using the prompts in `rasputin_adventure_image_prompts.md` (Claude Code with Nano Banana).
2. Save them with these exact filenames in a folder called `images/` next to the HTML file:
   ```
   images/
     ├── 01_moscow_night.png
     ├── 02_cottage_summons.png
     ├── 03_birch_forest.png
     ├── 04_troika_river.png
     ├── 05_tsar_palace.png
     ├── 06_wizard_tower.png
     ├── 07_meeting_rasputin.png
     ├── 08_great_spell.png
     └── 09_triumphant_ending.png
   ```
3. Open the HTML again. Images load automatically; placeholders disappear.

PNG or JPG both work — change the extension in the HTML if you use JPG (search for `.png` in the SCENES data near the top of the `<script>` block).

## What's in the game

**9 scenes** — title splash → cottage → forest → river → palace → tower → meeting → spell climax → ending.

**3 lyric gates** (drag-tile word-puzzles, not typed input — friendlier for a 6-year-old):
- Scene 2: *"There lived a certain man in Russia ___ ___"* → "long ago"
- Scene 4: *"He was big and strong, in his eyes a ___ ___"* → "flaming glow"
- Scene 6: The wizard's-name spell — assemble "RA RA RASPUTIN" from tiles to open the tower door

**3 bonus questions** at the Tsar's palace — earn the Star of Moscow for full marks. No failure penalty; gentle feedback either way.

**The spell-cast climax** — full-screen takeover, three escalating chant-button smashes, gold particle explosions, screen flash, screen shake, and (if voice toggle is on) browser speech synthesis intoning "Ra! Ra! Rasputin!" in a deep voice on each chant.

**Mishka the bear cub** — companion gained in the forest, shown in HUD throughout.

**Final stats screen** with title earned: Brave Apprentice / Spellcaster / Wizard / Grand Wizard of All Russia. Every title is honourable — no losers.

## Toggles in the HUD (bottom-right)

- **🔊 voice** — off by default (browser speech can be flaky). When on, it reads narration aloud and intones the spell-chant during climax. Toggle on if your friend's child likes that.
- **🎵 sfx** — sparkles, chimes, booms, fanfares. On by default.

## Design choices worth noting

- **Word tiles, not typed input.** A 6-year-old shouldn't be punished by spelling. The lyric gates present a small set of word tiles in shuffled order; the kid clicks them in the right sequence. Wrong clicks shake and play a soft boop, never a harsh fail. After 5 attempts the gate just opens with a kindly note.
- **Always-win design.** No game-over states. All paths reach the ending.
- **Lyric content is curated.** The song's adult lines (Moscow chicks, love machine, Russian Queen, women would desire, ecstasy) are entirely absent. The game uses only the kid-safe lines: long ago / flaming glow / terror and fear / preach the Bible like a preacher / and the chant. The chant is treated as a pure name-spell, no chorus completion.
- **Voice synthesis is opt-in.** Browser TTS quality varies wildly across devices. Default off so a bad voice doesn't ruin the climax. Recommend testing it on the device your friend will use before showing the kid.

## Tested for

- Desktop browsers (Chrome, Firefox, Safari, Edge)
- Tablet sizes (responsive)
- Low-graphics fallback (works without images)
- Single-file self-contained — no internet required after first load (Google Fonts will cache)

## Known gotchas

- **Speech synthesis on iOS Safari** sometimes won't fire on the first user gesture. If it stays silent, toggle the voice off and on again.
- **Web Audio** needs a user gesture to start. The first button click in the game initialises it — sounds may be silent on the very first beat of the title screen but kick in from there.
- **If images don't load**, check the `images/` folder is in the same directory as the HTML and filenames match exactly (case-sensitive on Mac/Linux servers).

## Next iterations if needed

Easy add-ons:
- More lyric gates (currently 3, song has plenty of safe lines for more)
- A second bear-companion choice (a wolf? an owl?)
- Custom apprentice name input on the title screen
- Save-state to localStorage so progress persists
- Print-to-PDF "certificate of completion"

Just ask.
