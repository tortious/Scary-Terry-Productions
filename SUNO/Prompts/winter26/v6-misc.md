# Suno V6: Style Box, Exclusions & Creative Slider Best Practices

The most important distinction when submitting your own lyrics is this:

**The Style Box should describe the music and vocal performance. The Exclusion Box should describe everything you don't want Suno introducing.**

You want Suno composing around your writing, not making creative decisions about how your lyrics should be written.

I researched Suno's V6 documentation, its creative controls, and community prompting techniques. There are several important changes and considerations worth incorporating.

## 1. Suno V6 prompting best practices

### A. Style Box structure

Your proposed framework is excellent. I'd refine the priority order slightly:

| Priority | Component | What to specify |
|---|---|---|
| 1 | Genre | Primary genre and subgenre |
| 2 | Tempo | BPM, half-time, rhythmic pocket |
| 3 | Vocal identity | Register, timbre, articulation, delivery |
| 4 | Drum architecture | Kick, snare, hi-hats, percussion |
| 5 | Bass | 808 character, sustain, slides, distortion |
| 6 | Instrumentation | Keys, synths, strings, guitars, samples |
| 7 | Atmosphere | Dark, cinematic, eerie, luxurious, etc. |
| 8 | Production | Stereo width, compression, clarity, layering |
| 9 | Arrangement | Verse dynamics, hook energy, transitions |
| 10 | Aesthetic | Overall sonic identity |

**Important observations about V6:**

- Be descriptive rather than relying on long lists of genre tags.
- Describe what instruments actually do, rather than simply naming them.
- Specify vocal characteristics rather than just saying male vocals.
- Avoid conflicting instructions.
- Put the most important characteristics toward the beginning.
- Don't waste characters describing things already covered in your Exclusion Box.
- Avoid excessively micromanaging every musical element.

Suno V6 is considerably better at interpreting natural-language production instructions than older generations. [Suno Help](https://help.suno.com/en/articles/13924481?utm_source=chatgpt.com)

### B. Exclusion Box

Use the Exclusion Box for negative instructions.

For example:

- Screaming
- Yelling
- Mumbling
- Speed rap
- Double-time delivery
- Unintelligible vocals
- Excessive ad-libs

Avoid putting negative instructions in the Style Box.

For example:

Bad:
`Dark trap with no screaming and no mumbling.`

Better:

Style:
`Dark cinematic trap with deep melodic male baritone vocals.`

Exclusions:
`screaming, mumbling`

This keeps the positive and negative instructions separate. Suno specifically provides Exclude Styles for controlling unwanted instrumentation, genres and vocal characteristics. [Suno](https://suno.com/release-notes/exclude-styles?utm_source=chatgpt.com)

### C. Creative sliders

Suno officially describes its Weirdness slider as ranging from predictable to chaotic, with 50% representing its normal behavior.

Style Influence controls how closely the generation follows your Style Box. [Suno Help](https://help.suno.com/en/articles/6141377?utm_source=chatgpt.com)

My recommended starting settings:

| Setting | Recommended | Purpose |
|---|---:|---|
| Weirdness | 25% | More predictable musical interpretation |
| Style Influence | 85% | Strong adherence to your production instructions |
| Variety | 0% | Preserve your manually written style instructions |

**Why these settings?**

- **Weirdness 25%:** You want creative musical interpretation without unnecessarily unpredictable results.
- **Style Influence 85%:** Your specific vocal and production requirements should take priority.
- **Variety 0%:** Suno's V6 FAQ specifically recommends reducing Variety to zero when you want to retain control of your manually written style prompts. [Suno Help](https://help.suno.com/en/articles/13924481?utm_source=chatgpt.com)

These are starting points, not universally optimal settings.

---

# 2. Ten Suno V6 Style Boxes

I've built these around distinct production identities rather than giving you ten slightly different descriptions of the same trap beat.

All are designed for Custom Mode with your own lyrics.

## 01. Luxury Villain — Chicago Trap

**Style Box:**

```text
Luxury villain Chicago trap, 136 BPM with a heavy half-time groove. Hard-hitting modern trap drums, tightly programmed kick, crisp punchy snare, sparse rolling hi-hats and syncopated percussion. Deep, clean, powerful sub-heavy 808 with controlled slides and sustained low-end pressure. Dark minor-key piano, ominous orchestral accents, atmospheric analog synths and subtle cinematic textures. Deep masculine melodic baritone lead, smooth resonant chest voice, confident conversational delivery, exceptionally clear diction and controlled melodic phrasing. Occasional layered vocal chops and low-pitched melodic accents. Expensive, sinister, unapologetically confident atmosphere. Polished modern commercial mix, centered upfront vocals, wide atmospheric instrumentation, powerful controlled bass and crisp percussion.
```

**Sliders:** Weirdness 25% | Style Influence 85% | Variety 0%

---

## 02. Exorcist — Cinematic Horror Trap

**Style Box:**

```text
Dark cinematic horror trap, 134 BPM, heavy half-time rhythmic feel. Deep booming 808s, thunderous kick, sharp snare and restrained syncopated hi-hats. Eerie minor-key piano, dissonant church organ, haunting celesta, reversed string textures and ominous orchestral drones. Subtle supernatural atmospheric effects and unsettling cinematic transitions. Deep clean male baritone with an ominous melodic quality, controlled conversational verses, precise consonants and resonant sustained notes. Hypnotic vocal chops pitched down and occasionally shifted an octave higher for contrast. Sinister Halloween atmosphere, psychological horror aesthetic, dramatic but rhythmically restrained. High-definition modern trap production, massive sub-bass, crisp drums, spacious cinematic ambience and clearly intelligible vocals.
```

**Sliders:** Weirdness 35% | Style Influence 90% | Variety 0%

---

## 03. Melodic Gangsta Trap — Vocal Chop Focus

**Style Box:**

```text
Melodic gangsta trap, 138 BPM with a strong half-time pocket. Hard punchy trap percussion, tightly controlled kick, crisp snare, intricate but restrained hi-hat patterns and deep sliding 808 bass. Repeating melodic vocal chops form the central instrumental hook, incorporating clean octave shifts, twelve-semitone pitch variations and rhythmic stuttering phrases. Dark atmospheric piano, minimal synth pads and subtle melodic counterpoints. Deep masculine baritone rap vocal, smooth clean timbre, confident conversational delivery, precise articulation and naturally melodic phrasing. Strong separation between lead vocals and instrumental vocal samples. Hypnotic, sinister, luxurious street aesthetic. Modern polished commercial mix, punchy transients, prominent bass and wide stereo textures.
```

**Sliders:** Weirdness 30% | Style Influence 90% | Variety 0%

---

## 04. Smoky Lounge — Villain Crooner Rap

**Style Box:**

```text
Dark sophisticated lounge hip-hop with smoky 1950s jazz-club influences, 88 BPM with a relaxed heavy pocket. Warm upright bass, brushed snare, restrained live percussion, muted jazz trumpet, smoky tenor saxophone, vintage piano and subtle vibraphone accents. Deep resonant masculine baritone with a smooth smoky crooner quality, effortless conversational rap delivery and occasional sustained melodic phrases. Rich chest resonance, immaculate diction, restrained vibrato and understated vocal confidence. Warm analog tape character, intimate nightclub atmosphere, sophisticated noir aesthetic and understated cinematic tension. Tasteful room ambience, warm stereo imaging, organic instrumentation, detailed vocal presence and controlled low frequencies.
```

**Sliders:** Weirdness 25% | Style Influence 85% | Variety 0%

---

## 05. Orchestral Noir — Cinematic Gangsta Rap

**Style Box:**

```text
Cinematic orchestral gangsta rap, 132 BPM with a powerful half-time groove. Heavy modern trap drums, booming sustained 808 bass, sharp snare and restrained rolling percussion. Dramatic minor-key orchestral strings, ominous French horns, dark grand piano, low-register cello and sophisticated cinematic brass arrangements. Sparse orchestral stabs punctuate the verses while layered strings gradually expand the instrumental atmosphere. Deep masculine clean baritone rap vocal, commanding conversational delivery, precise articulation, smooth melodic inflections and controlled intensity. Opulent villain aesthetic, dark luxury, suspenseful cinematic atmosphere. Expansive orchestral stereo field, centered dry lead vocal, powerful controlled low end and polished modern hip-hop mastering.
```

**Sliders:** Weirdness 30% | Style Influence 85% | Variety 0%

---

## 06. Minimalist Trap — Cold-Blooded Confidence

**Style Box:**

```text
Minimalist dark trap, 136 BPM with a heavy half-time rhythmic pocket. Sparse hard-hitting kick and snare, precise syncopated percussion, occasional crisp hi-hat rolls and an enormous deep sustained 808 bass. Minimal melodic arrangement built around a sinister repeating two-note piano motif, subtle atmospheric synth drones and occasional low orchestral accents. Deep clean masculine baritone rap vocal, smooth resonant tone, calm intimidating delivery, natural conversational cadence and exceptionally clear diction. Instrumental space deliberately surrounds the lead vocal. Restrained melodic elements, hypnotic repetition, cold luxury aesthetic and understated aggression. Modern studio production, powerful mono-compatible sub-bass, crisp transients, dry upfront vocals and carefully controlled stereo ambience.
```

**Sliders:** Weirdness 20% | Style Influence 90% | Variety 0%

---

## 07. Soulful Sample Trap — Vintage Meets Modern

**Style Box:**

```text
Soulful sample-based hip-hop blended with contemporary trap, 136 BPM and a pronounced half-time groove. Warm chopped soul samples, vintage electric piano, gospel-influenced chord voicings, atmospheric string fragments and subtle vinyl texture. Hard modern trap kick, crisp snare, restrained syncopated hi-hats and deep rounded 808 bass with occasional melodic slides. Deep masculine baritone rap vocal, clean resonant timbre, conversational rhythmic delivery, smooth melodic phrasing and precise diction. Nostalgic harmonic warmth contrasted against dark modern percussion. Sophisticated sample manipulation, hypnotic repeating motifs, spacious atmospheric production and polished contemporary low-end engineering. Confident, luxurious and slightly melancholic aesthetic.
```

**Sliders:** Weirdness 35% | Style Influence 85% | Variety 0%

---

## 08. Dark R&B Trap — Melodic Villain

**Style Box:**

```text
Dark atmospheric R&B trap, 134 BPM with a relaxed half-time pulse. Deep rounded sub-bass, restrained sliding 808s, punchy kick, crisp snare and delicate syncopated hi-hat patterns. Haunting minor-key electric piano, atmospheric analog synthesizers, spacious pads and subtle reversed melodic textures. Deep masculine baritone lead with a smooth clean crooning quality, intimate conversational verses, controlled melodic phrasing and sustained resonant notes. Natural vocal layering, tasteful octave harmonies and occasional pitched vocal-chop accents. Seductive nocturnal atmosphere, sophisticated dark luxury aesthetic and cinematic undertones. Wide atmospheric production, intimate centered vocals, controlled reverberation, detailed percussion and deep polished low frequencies.
```

**Sliders:** Weirdness 30% | Style Influence 85% | Variety 0%

---

## 09. Industrial Noir Trap — Mechanical Darkness

**Style Box:**

```text
Dark industrial trap, 138 BPM with a crushing half-time groove. Heavy distorted electronic percussion, tightly controlled kick, metallic snare, mechanical rhythmic accents and deep sustained sub-heavy 808 bass. Ominous industrial synth drones, metallic atmospheric textures, dissonant minor-key piano and sparse cinematic string accents. Deep clean masculine baritone rap vocal, controlled intimidating conversational delivery, smooth resonance, precise articulation and deliberate melodic inflections. Subtle mechanical sound design, dark reverberant transitions and carefully layered electronic textures. Futuristic dystopian luxury aesthetic, sinister and sophisticated rather than chaotic. Powerful modern production, punchy transients, centered upfront vocals, controlled distortion and expansive atmospheric stereo imaging.
```

**Sliders:** Weirdness 35% | Style Influence 85% | Variety 0%

---

## 10. High-End Club Trap — Melodic Street Anthem

**Style Box:**

```text
Polished high-end melodic trap, 140 BPM with a strong half-time bounce. Hard punchy kick, crisp snare, intricate restrained hi-hat programming, syncopated percussion and powerful deep 808 bass with smooth slides. Catchy minor-key synthesizer motifs, dark piano accents, atmospheric pads and rhythmic vocal-chop melodies. Deep masculine baritone rap vocal, clean smooth timbre, confident conversational delivery, precise diction and naturally melodic hook phrasing. Layered melodic vocal accents, memorable repeating instrumental motifs and dynamic transitions between sparse verses and fuller hooks. Expensive modern Chicago street aesthetic, sinister but energetic, luxurious and commercially polished. Wide stereo production, powerful controlled bass, crisp drums and prominent intelligible vocals.
```

**Sliders:** Weirdness 25% | Style Influence 90% | Variety 0%

---

# 3. Universal Exclusion Box

This is designed to be reusable across all ten styles.

It incorporates your recurring vocal preferences and excludes unwanted genre drift.

**Universal Exclusion — 471-character target (under 500):**

```text
screaming, yelling, shouting, mumbling, speed rap, double-time rapping, rushed vocals, unintelligible lyrics, poor diction, slurred articulation, gravelly vocals, excessive vocal distortion, whispering, excessive ad-libs, constant vocal runs, robotic vocals, excessive autotune, female lead vocals, rock, metal, country, bluegrass, folk, EDM, dubstep, excessive percussion, muddy bass, distorted low-end, lo-fi recording, thin vocals, harsh treble
```

This is intentionally broad. Some individual songs may benefit from removing exclusions that conflict with their intended sound.

---

# 4. How I'd Actually Use These Settings

A few additional recommendations specifically for working with your own lyrics:

| Component | Recommendation |
|---|---|
| Mode | Custom |
| Model | V6 |
| Lyrics | Your original lyrics |
| Style | One of the ten above |
| Exclusions | Universal exclusion |
| Weirdness | 25–30% initially |
| Style Influence | 85–90% |
| Variety | 0% |

### Three particularly important considerations

**1. Don't confuse vocal melody with speed.**

You can request melodic rap, varied cadence, rhythmic phrasing and complex vocal melodies without encouraging rapid-fire delivery.

**2. Don't overcomplicate the vocal instructions.**

A deep, clean, resonant baritone with precise diction is a much clearer instruction than requesting ten different vocal characteristics simultaneously.

**3. Use section-specific instructions when necessary.**

Suno can interpret additional directions in lyric-section headers. For example:

`[VERSE 1 | deep conversational baritone, restrained melodic cadence]`

`[HOOK | melodic baritone, sustained notes, layered vocal harmonies]`

This lets you change the performance without unnecessarily changing the underlying production identity. [Reddit](https://www.reddit.com/r/SunoAI/comments/1wehqi9/suno_v6_prompting_guide_compiled_from_your_reddit/?utm_source=chatgpt.com)


---

## 5. My Recommended Starting Combinations

| Desired result | Style Box | Weirdness | Influence |
|---|---|---:|---:|
| Luxury villain rap | 01 | 25% | 85% |
| Dark Halloween trap | 02 | 35% | 90% |
| Vocal-chop-heavy trap | 03 | 30% | 90% |
| Smoky crooner rap | 04 | 25% | 85% |
| Cinematic gangsta rap | 05 | 30% | 85% |
| Minimalist hard trap | 06 | 20% | 90% |
| Soulful modern trap | 07 | 35% | 85% |
| Dark melodic R&B | 08 | 30% | 85% |
| Industrial villain rap | 09 | 35% | 85% |
| Commercial melodic trap | 10 | 25% | 90% |

**My top three starting points are 01, 03 and 05.**

They provide three distinct identities while preserving the deep melodic vocal character, polished production and sinister atmosphere that define the sound you're pursuing.

One final point: I would keep the universal Exclusion Box relatively consistent and change the Style Box depending on the song. That gives you a repeatable baseline without forcing every song into the same instrumental arrangement.
