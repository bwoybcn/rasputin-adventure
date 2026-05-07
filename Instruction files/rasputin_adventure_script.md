# Rasputin Adventure — Game Script

Reading-level target: **age 7–8**, with a "read aloud" voice option for younger players. Plain language, short sentences, occasional bigger word in context.

Tone: warm, brave, slightly comic. Friendly characters. No peril that lasts more than a beat. Always-win design — wrong lyric answers lead to gentle hints, never failure.

---

## The lyric content (kid-safe selections)

Lines used for testing knowledge — all from the song, all kid-appropriate:

- "There lived a certain man in Russia long ago"
- "He was big and strong, in his eyes a flaming glow"
- "Most people look at him with terror and with fear"
- "He could preach the Bible like a preacher"
- "RA RA RASPUTIN" (chant)

Lines deliberately NOT used: any line with "Moscow chicks", "lover", "love machine", "women would desire", "Russian Queen", or "ecstasy". The chant is used as a pure name-spell — three repetitions of "RA RA RASPUTIN", no chorus completion required.

---

## Scene 1 — Russia, Long Ago

**Image slot:** `01_moscow_night.png`

**Text (page-by-page, with "Continue" button between each):**

> *Long, long ago, in old Russia, there lived a certain man.*
>
> *He was big and strong. His eyes shone with a flaming glow.*
>
> *Some people looked at him with fear. But others knew the truth — he was the greatest wizard in all of Russia.*
>
> *His name was RASPUTIN.*
>
> *And tonight... he is going to need YOUR help.*

**Choice (one button):**
- Begin the adventure →

---

## Scene 2 — The Magic Scroll

**Image slot:** `02_cottage_summons.png`

**Text:**

> *You are warm and cosy in your wooden cottage. Snow falls outside the frosted window. A samovar steams on the table.*
>
> *Suddenly — FLASH! A shining scroll appears in mid-air and lands gently on your table. It glows with golden writing.*

**Choice:**
- Reach for the scroll
- Look out the window first

*(If "look out the window first":)*

> *You see deep snow, a silver moon, and far away — three white horses pulling a sleigh, waiting just for you. The scroll is still glowing. Better open it!*

**Lyric Gate 1:**

> *The scroll is sealed with old Russian magic. Only those who know the song of the great wizard can open it.*
>
> *Speak the missing words!*
>
> ***"There lived a certain man in Russia ____ ____"***

[Input. Accepts "long ago" with any spelling/punctuation.]

**Success:**
> *The seal CRACKS open! Golden words fly into the air:*
>
> *"BRAVE APPRENTICE — RIDE TO THE TOWER OF RASPUTIN. THE TSAR HAS NEED OF HIS GREAT MAGIC. YOUR TROIKA AWAITS YOU OUTSIDE."*

**Hint (after 1 wrong attempt):**
> *Hmm, not quite! It's the very first words of the song...*

**Hint (after 2):**
> *It rhymes with "snow"!*

(Always proceed eventually — never block.)

---

## Scene 3 — The Silver Birch Forest

**Image slot:** `03_birch_forest.png`

**Text:**

> *Your sleigh stops at the edge of a great silver birch forest. The path ahead is dark — but you hear a tiny WHIMPER from behind a tree.*

**Choice:**
- Step closer, very gently
- Call out: "Don't be afraid!"
- Sing a little of the song to comfort whoever is there

*(All three converge with slightly different flavour text:)*

- *Gentle:* "You tiptoe through the snow..."
- *Call out:* "Your friendly voice carries through the trees..."
- *Sing:* "You hum 'ra ra rasputin' very softly. The whimpering stops..."

**Then:**

> *Out steps a tiny brown bear cub with a little red scarf! He has lost his family. He looks at you with the saddest eyes you have ever seen.*

**Choice:**
- Bring him along — you might need a friend!
- Help him find his family first

*(Either way:)*

> *You search the forest, but his family is far away. The cub climbs into your sleigh and curls up by your feet. You name him MISHKA.*
>
> ***Mishka the bear cub is now your loyal companion!***

[HUD update: 🐻 Mishka added.]

---

## Scene 4 — The Frozen River

**Image slot:** `04_troika_river.png`

**Text:**

> *Your three white horses thunder onto a vast frozen river. Above you, the night sky dances with green and purple lights — the AURORA.*
>
> *Mishka claps his paws together with joy.*
>
> *But suddenly — CRACK! The ice splits open in front of the horses!*

**Choice:**
- Whip the horses faster!
- Shout the magic words from the song!

*(Whip path:)*
> *The horses LEAP — but the ice keeps cracking! You'll need magic to save them. Quickly — sing the song!*

**Lyric Gate 2:**

> *Sing out the magic words to freeze the ice solid again!*
>
> ***"He was big and strong, in his eyes a ____ ____"***

[Input. Accepts "flaming glow" forgivingly.]

**Success:**
> *GOLDEN LIGHT bursts from your hands! The cracks in the ice freeze SOLID. The horses race across to safety, manes streaming!*
>
> *Mishka cheers: "YOU REALLY KNOW THE SONG!"*

---

## Scene 5 — The Tsar's Palace

**Image slot:** `05_tsar_palace.png`

**Text:**

> *Tall golden doors swing open. You stand in a grand throne room of gold and crimson. On a great golden throne sits the TSAR himself — kindly, white-bearded, twinkling.*
>
> ***Tsar:** "Aha! The brave young apprentice! Tell me, child — do you truly know the wizard's song?"*

**Choice:**
- Yes, every single word!
- I think so... mostly!

*(Both lead to:)*

> *The Tsar leans forward, eyes shining. "Three questions, then. Answer them well, and I shall grant you a great gift — the **STAR OF MOSCOW**, a token of mighty power!"*

**Bonus Round (3 questions, no failure penalty):**

**Q1:** *"Most people looked at him with terror and with..."*
- Answer: **fear**

**Q2:** *"He was big and..."*
- Answer: **strong**

**Q3:** *"He could preach the Bible like a..."*
- Answer: **preacher**

**Score outcomes (HUD reflects this):**
- 3/3 → ★★★ STAR OF MOSCOW (biggest fireworks at climax)
- 2/3 → ★★ Tsar's Blessing
- 1/3 → ★ Tsar's Nod
- 0/3 → "You'll do well enough, brave one!" (no star, but still proceed warmly)

> *The Tsar rises and waves his great staff. "Now GO! Find Rasputin! Russia depends on you!"*

---

## Scene 6 — The Wizard's Tower

**Image slot:** `06_wizard_tower.png`

**Text:**

> *At last — the lonely tower of Rasputin! It rises above the snowy pines, twisted and tall.*
>
> *The door is bound with iron chains and great glowing runes. There is no handle. There is no key.*
>
> *A deep voice booms from the door:*
>
> ***"WHO COMES TO MY TOWER?"***

**Lyric Gate 3 — THE BIG ONE:**

> *Only the wizard's NAME, chanted three times, will open this door!*
>
> *Type the spell, brave apprentice...*

[Input. Accepts anything containing "rasputin" — generously matched.]

**Success:**
> *Your voice BOOMS through the forest!*
>
> *The chains SHATTER!*
>
> *The runes dissolve in showers of golden sparks!*
>
> *The great door swings open with a long, deep groan...*

---

## Scene 7 — The Wizard Himself

**Image slot:** `07_meeting_rasputin.png`

**Text:**

> *And there he is. The greatest wizard in all of Russia. Tall, dark-bearded, eyes glowing with warm golden light.*
>
> ***Rasputin:** "Welcome, young one. I have been waiting. You know my name. You know the song. That means you have the GIFT."*
>
> *He explains: a terrible winter storm is coming, sent by a jealous old enchanter. Only the GREATEST SPELL IN ALL OF RUSSIA can banish it. And he cannot cast it alone.*
>
> ***Rasputin:** "Are you ready, brave apprentice?"*

**Choice:**
- I am READY!
- Show me the spell first

*(If "show me first":)*
> *Rasputin smiles. His eyes twinkle. "You already know it, little one. You have known it all along."*

*(Either way:)*

> *He raises his staff. "To the rooftop! The storm comes!"*

---

## Scene 8 — THE GREAT SPELL ⚡

**Image slot:** `08_great_spell.png`

**Text (intro):**

> *You stand on the tower's rooftop with Rasputin. The sky above is BLACK with the storm. The wind howls. Mishka clings to your boot.*
>
> ***Rasputin:** "Now — chant with me! Three times! As LOUD as you can!"*

### THE CLIMAX — three rounds of spell-chanting

Each round: full-screen takeover, big input box, prompt "CHANT THE SPELL!"

[Input accepts anything containing "rasputin".]

**Round 1:**
- On entry: screen flashes gold, particles burst outward, "RA RA RASPUTIN!" appears in giant Yeseva One Cyrillic-feeling letters, voice synth (if available) intones it, satisfying boom + chime.
- Prompt: *"AGAIN! Louder!"*

**Round 2:**
- BIGGER flash. More particles. Screen shake. Voice deeper.
- Prompt: *"ONE MORE TIME!"*

**Round 3 — final:**
- HUGE flash. White-out to gold. Particles everywhere. Speech says it longest. Fireworks scaled by Star of Moscow score. Mishka cheers.

> *The storm SHATTERS into a million pieces!*
> *Black clouds dissolve into golden sparkles.*
> *The aurora flares.*
> *The stars come out one by one.*
>
> ***You did it!***

[Auto-advance after 3 seconds.]

---

## Scene 9 — A Hero of Old Russia

**Image slot:** `09_triumphant_ending.png`

**Text:**

> *Old Russia is saved! In Moscow, the Tsar holds a great feast in your honour.*
>
> *Fireworks bloom in red, gold, green and violet over the Kremlin domes.*
>
> *Mishka eats far too many honey cakes.*
>
> *And Rasputin himself raises his staff in salute to YOU.*
>
> ***Rasputin:** "You have a true wizard's heart, little one. Russia thanks you. And so do I."*

**Stats display:**
- Lyric spells cast: X / 3
- Tsar's questions answered: X / 3
- Title earned, based on total:
  - 6/6 → **GRAND WIZARD OF ALL RUSSIA**
  - 4–5 → **WIZARD**
  - 2–3 → **SPELLCASTER**
  - 0–1 → **BRAVE APPRENTICE**

(Every title is honourable — no "loser" rank.)

**Buttons:**
- Play Again
- The End

---

## Lyric input matching rules

All lyric gates use forgiving matching:

1. Normalize input: lowercase, strip punctuation, collapse whitespace
2. Normalize target the same way
3. Accept if normalized input **contains** normalized target (so "long ago please" matches "long ago")
4. Accept if normalized target **contains** normalized input (so "longago" matches "long ago" — handles missing space)

The "rasputin" gate just checks: does normalized input contain the substring "rasputin"? Anything wrapping it is fine.

After 1 wrong attempt: gentle hint
After 2 wrong attempts: bigger hint
After 3 wrong attempts: reveal answer and accept anything

Wrong-answer feedback is always warm: *"Hmm, not quite!"* / *"Almost!"* / *"Try the very first line of the song!"* — never harsh.
