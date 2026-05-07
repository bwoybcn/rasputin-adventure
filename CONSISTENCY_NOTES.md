# Rasputin Adventure — Consistency Notes

Running log of observations from each generated image. Used to keep style and characters consistent across scenes.

## Generation setup

- Model: `gemini-2.5-flash-image` (Nano Banana, the stable image model)
- API: `generativelanguage.googleapis.com/v1beta/models/.../generateContent`
- **Aspect ratio MUST be set via `generationConfig.imageConfig.aspectRatio = "16:9"`** — putting "16:9" in the prompt text alone is ignored.
- Output: PNG, ~1280x720-ish.

## Locked style (validated against Scene 1)

- **Sky**: deep cobalt / indigo with scattered cream-white stars and large stylized 6-point snowflakes.
- **Architecture palette**: warm cream/ivory walls with red brick accents, multicolor onion domes (red-and-white striped, emerald, cobalt patterned, gold).
- **Snow**: silvery-pale, soft drifts, occasional sparkle.
- **Linework**: clean storybook outlines, painterly fills, fine gold filigree edges where appropriate.
- **Mood**: warm picture-book leans STRONGER than Palekh lacquer — bright friendly children's-book look, not solemn icon style. This is the right read for the audience.
- **No text / no Cyrillic**: confirmed reliable when prompt says "No text, no letters, no words."

## Per-image observations

### Scene 1 — Moscow night (`scene_01_moscow.png`)

- Saint Basil's-style cathedral cluster centered, Kremlin wall foreground with crenellations and a gated tower.
- Full silvery moon upper-right ringed by faint halo, 16:9 frame.
- Onion-dome colors that landed well: red-with-white-stripe (signature), green-pineapple-pattern, blue-gold-checker, plain gold.
- Confirms: style preamble + simple location description is enough. Don't over-describe — model fills in nice detail.

### Apprentice ref (`ref_apprentice.png`)

- Wavy blond hair lands reliably — curly / slightly tousled, medium length.
- Coat reads as long red caftan with gold braid trim down the front and along hem — looks more like a coat-robe than a Western coat. This is fine and very Russian-fairytale.
- Brass-button detail came through as toggle/loop closures with gold accents — close enough, don't fight it.
- Fur-lined hood pushed back: visible at neck.
- Boots look like brown leather boots, NOT soft felt valenki. The model resists the felt-valenki specifically — best to just say "brown boots" and let the artwork breathe.
- Small leather satchel reads correctly when described as "slung across his shoulder."
- Eyes read blue but small in frame — the rosy cheeks + blond curls do most of the identification work.

**Reuse rule for the apprentice in future scenes**:
> 8-year-old boy, wavy blond hair, rosy cheeks, blue eyes, long bright-red wool coat with gold braid trim and brass buttons, fur-lined hood at his neck, brown boots, small brown leather satchel across his shoulder.

That short version reproduces him reliably — don't pile on more detail.

### Rasputin ref (`ref_rasputin.png`)

- Tall papakha hat lands beautifully — clearly furry, black, tall, brimless. Hold this term.
- Long dark brown beard reaches the chest ✓.
- Midnight-blue robe with silver stars + crescent moons reads perfectly — keep this exact phrasing.
- Wooden staff with amber crystal at the tip ✓.
- Reads as kindly Orthodox-mystic / wizard hybrid — very on-brand for Russian fairytale wizard. The "warm welcoming smile" line in the prompt produced a calm contemplative expression instead of a big smile. To force a brighter smile in scene context, say "wide warm smile, eyes crinkled with kindness."
- Eye-glow detail (golden light from eyes) was subtle — to make it pop in story scenes, say "eyes glowing with soft golden light."

**Reuse rule for Rasputin in future scenes**:
> Tall kindly wizard, long flowing dark brown beard to his chest, weathered grandfatherly face, eyes glowing softly with golden light, long midnight-blue velvet robe embroidered with silver stars and crescent moons, tall black fur papakha hat, tall wooden staff topped with a glowing amber crystal.

### Scene 2 — Izba summons (`scene_02_summons.png`)

- Apprentice character matches the reference sheet — blond curls, rosy cheeks, red-and-gold coat all carried through. Cross-scene character consistency works.
- Pechka (tile stove) rendered gorgeously — bold folk-patterned reds/teals, glowing fire, big presence in the frame. Use the exact phrase "pechka (large painted tile stove) with hand-painted folk patterns."
- Samovar reads on first try, no need to over-describe.
- "Wonder-struck expression" lit from below by the scroll = strong storytelling shot.
- **Issue: garbled fake-text on the scroll.** Despite "no text, no letters, no words" the model still drew text-like marks. For any scroll/book scene, replace "covered in glowing gold writing" with a stronger anti-text formulation: *"covered in mysterious abstract glowing golden symbols and decorative swirls — not real letters or words, no Cyrillic, just shimmering marks of light."*

**General shortened apprentice tag (validated working)**:
> 8-year-old boy with wavy blond hair, rosy cheeks, blue eyes, long bright-red wool coat with gold braid trim and brass buttons, brown boots.

### Scene 3 — Birch forest (`scene_03_birch_forest.png`)

- **Critical lesson — gender drift.** First attempt rendered the apprentice as a girl with long wavy blond hair. Trigger: "wavy blond hair + rosy cheeks + long red wool coat" together pull feminine. Bare-minimum fix that worked:
  - Lead the description with "a young boy, about 8 years old, clearly a boy with a friendly boyish face."
  - Use "**short tousled** blond hair" instead of "wavy blond hair."
  - Use "**knee-length** bright-red wool coat" instead of "long red coat" — long red coat reads as a dress.
- **Updated apprentice tag (use everywhere from here)**:
  > A young boy, about 8 years old, clearly a boy with a friendly boyish face, short tousled blond hair, rosy cheeks, bright blue eyes, wearing a knee-length bright-red wool coat with gold braid trim and brass buttons, fur-lined hood pushed back at his neck, brown boots, small brown leather satchel slung across his shoulder.
- **Frame creep.** Scene 3 came out with an ornate burgundy-and-gold filigree decorative border framing the picture. Scenes 1 and 2 were full-bleed. To keep consistency across the set, future prompts should append: *"Full-bleed illustration, no decorative border or frame around the picture, no signature, no watermark."*
- **Bear cub** rendered well with one rule: keep the red scarf as the visual anchor. Big friendly dark eyes, fluffy brown fur. He showed slightly more than just "eye and nose" but that read as friendlier and works.
- **Setting**: birch forest with blue moonlight + magical golden sparkles is a lovely look — keep this exact phrasing.

### Scene 4 — Troika across frozen river (`scene_04_troika.png`)

- "Full-bleed illustration, no decorative border or frame" worked — no frame this time. Keep this line in every prompt from now on.
- The three white horses + red-and-gold khokhloma sleigh + green/violet aurora composition is excellent on first try. Aurora reads as bright neon teal/violet ribbon, very kid-friendly magical.
- Apprentice with hood UP avoids the satchel visibility problem and still reads as the same character — short blond hair flying, thrilled face.
- Bear cub renders smaller in action scenes but the red scarf is sufficient as the "it's still him!" visual anchor.
- "Snow sprays up dramatically from the horses' hooves" produces nice motion.
- **General lesson**: action / wide shots don't need a long character description; one line per character is enough when there's a lot of scenery.

### Scene 5 — Tsar's palace (`scene_05_tsar_palace.png`)

- "Jolly round-faced older Tsar with long white beard + crimson ermine-trimmed robe" produces a delightfully Santa-like figure. Kid-friendly. Hold this description.
- Throne-room beats that all rendered cleanly: gilded columns, vaulted ceiling with gold stars on deep blue, gilt-frame icons on walls, polished checkered marble floor, long crimson runner, gold throne on a dais, golden chandeliers.
- Steaming samovars on side tables = nice atmospheric detail, do not skip.
- Apprentice scale: he reads small in a grand interior — that's the right power dynamic for "approaches the throne." Don't over-zoom on him.
- Full-bleed maintained, no border. Keep the no-frame line in every prompt.

### Scene 6 — Wizard's tower (`scene_06_wizard_tower.png`)

- One-shot success. The detailed environment description ("weathered grey-blue stones, tall arched window halfway up glowing warm orange-gold, conical roof, eight-pointed star weathervane, iron-bound door, snow drifts, ringed by tall pine trees, purple-violet sky with green aurora streamers") is essentially a list of beats and the model rendered all of them.
- Aurora streamers + violet sky = magical-not-scary tone exactly.
- **Lesson**: for atmosphere/landscape scenes (no characters), a paragraph of layered detail produces lovely results. Don't be sparse on environments.

### Scene 7 — Meeting Rasputin (`scene_07_meeting_rasputin.png`)

- **Both characters in one frame held identity** — Rasputin's papakha + dark beard + starry robe and the apprentice's blond curls + red coat both rendered correctly side-by-side. The trick was using both full reuse tags inline (don't shorten them when both characters share a scene).
- The anti-text formula worked on the spellbook: "pages glowing softly with abstract shimmering golden symbols (not real letters)" — no garbled letterforms this time.
- "Wide warm smile, eyes crinkled with kindness" produced a brighter, friendlier Rasputin than the reference sheet (which came out contemplative). Use this phrase when you want him cheerful in a scene.
- Wizard's-study clutter (books, potions, herbs, astrolabes, lectern, hearth) renders well as one rich background. No need to choreograph individual props.

**Pattern for two-character scenes**: list each character's full reuse tag back-to-back as separate sentences. Don't try to merge them into one run-on description — the model loses traits when characters share clauses.

### Scene 8 — The great spell (`scene_08_great_spell.png`)

- "Maximum drama and wonder" as a tag at the start of the prompt + concentric energy rings + spiraling khokhloma filigree = visual fireworks. Hold this construction.
- Both characters held identity in another two-handed shot — confirms the back-to-back-sentences pattern.
- "Faces lit dramatically from below by spell light" produces strong character lighting; the gold energy reflects on both faces.
- **Lesson**: magical/abstract scenes still benefit from listing concrete graphic ingredients (golden energy, cobalt-blue, concentric rings, snowflakes, sparkles, khokhloma filigree). Telling the model "magical light" alone is too vague; naming the elements gives it a checklist.

### Scene 9 — Triumphant ending (`scene_09_ending.png`)

- Four-character group portrait + horses + sleigh + domes + fireworks + aurora — all in one shot, all rendered. Listing each character on its own paragraph + spelled-out spatial position ("In the middle... To his left... To his right... At their feet...") was decisive.
- Tsar's crown rendered slightly more as a fur-trimmed cap than a tall jewelled crown, but the white beard + crimson ermine-trimmed robe make the identity unmistakable. If a future scene needs a clearly tall jewelled crown, say "tall pointed golden crown with prominent ruby and pearl jewels."
- Bear cub final appearance: red scarf + brown fluff + sitting up = consistent with Scenes 3 and 4.
- Lesson: for ensemble shots, give each character its own sentence AND its own spatial position word ("In the middle / To his left / To his right / At their feet / Behind them").

---

## Master rules for any future Rasputin scene

1. **Always set `imageConfig.aspectRatio = "16:9"` in the API call**, not just in the prompt text.
2. **Style preamble (first paragraph of every prompt, verbatim)**:
   > Children's storybook illustration in the style of Russian lacquer miniature painting blended with warm picture-book art. Rich jewel tones, gold leaf accents, soft painterly textures, fine brushwork.
3. **Always end every prompt with**:
   > No text, no letters, no words. No signature, no watermark. Full-bleed illustration, no decorative border or frame around the picture.
4. **Apprentice tag (validated, do not edit)**:
   > A young boy, about 8 years old, clearly a boy with a friendly boyish face, short tousled blond hair, rosy cheeks, bright blue eyes, wearing a knee-length bright-red wool coat with gold braid trim and brass buttons, brown boots, small brown leather satchel slung across his shoulder.
5. **Rasputin tag (validated, do not edit)**:
   > A tall kindly wizard with a long flowing dark brown beard reaching his chest, weathered grandfatherly face, eyes glowing softly with golden light, wearing a long midnight-blue velvet robe embroidered with silver stars and crescent moons, a tall black fur papakha hat, holding a tall wooden staff topped with a glowing amber crystal.
6. **Tsar tag**:
   > A jolly round-faced older Tsar with a long flowing white beard, bushy white eyebrows, twinkling kind eyes, wearing a golden crown set with rubies and pearls and a crimson velvet robe trimmed with white ermine fur.
7. **Bear cub tag**:
   > A fluffy brown bear cub with big friendly dark eyes and a small knitted red scarf around its neck.
8. **Multi-character composition**: give each character its own sentence and its own spatial position word ("In the middle / To his left / Beside him / At their feet / Behind them"). Never merge characters into a single clause.
9. **Anything written or text-like (scrolls, books, signs)**: replace "writing" with *"abstract shimmering golden symbols (not real letters)"* — this prevents garbled fake-Cyrillic.
10. **Gender markers for the apprentice are mandatory**: lead with "clearly a boy with a friendly boyish face" + "short tousled blond hair" + "knee-length coat" (never "long coat" + "wavy hair" alone — those drift feminine).

## Tooling left behind

- `_generate.py` — single-shot image generator. Usage: `python _generate.py <output_filename_no_ext> _prompt.txt`. Reads prompt from `_prompt.txt` to avoid shell-escape pain.
- `_prompt.txt` — scratch file holding the most recent scene's prompt (overwritten each run).
- Both files are kept so any single scene can be re-rendered later by editing `_prompt.txt` and re-running.



