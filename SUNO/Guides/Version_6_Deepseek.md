**Verification pass complete.** I checked the prior guide against the current v6.1 documentation surface (Suno's official v6.1 page, the `bitwize-music-studio/claude-ai-music-skills` best-practices, creative-sliders, genre-practices and artist-blocklist references, and the SunoAPI field-limit docs). The core mechanics below are confirmed; **nothing broken was changed**. The only adjustments are small precision fixes and the addition of a few verified details that were implicit before.

---

# Suno v6.1 — Hip-Hop/Rap Style Box Project Instructions

**Applies to:** Suno v6.1 and v6.1-wild (Pro/Premier/Platinum), plus v6-mini where noted.  
**Scope:** Every style-box request for hip-hop/rap subgenres.  
**Companion docs:** `creative-sliders.md`, `genre-practices.md`, `best-practices.md`.

**These are starting-point recommendations, not Suno-official defaults.** Start at the stated baseline, generate once, then dial by ear.


## 1. The Style Box — Sound Only

The Style box is for **sound**: genre/era, tempo, vocal identity, instruments, production texture, mood. No story, no lyrics, no artist names.

**Character limit:** 1,000 characters. Aim for roughly 400–600 on a hip-hop prompt; stop when every descriptor is doing distinct work.

### 1.1 The Working Formula

> `[Genre/era] + [BPM] + [Vocal description] + [2–3 beat/instrument anchors] + [Production note] + [Mood]`

A reliable hip-hop order:

1. **Subgenre + era** — "90s East Coast boom bap," "dark modern trap," "Memphis chopped & screwed."
2. **One BPM number** — e.g. `90 BPM`, `140 BPM half-time`. Never two tempos.
3. **Vocal identity** — gender, delivery, placement. "Male rapper, calm conversational flow, sits slightly behind the beat."
4. **Beat anchors (2–3)** — name the actual drums and bass. Hip-hop prompts live or die here.
5. **Production texture** — dry vocal, vinyl crackle, tape warmth, muddy low end, crisp mix.
6. **Mood** — one or two words.

### 1.2 Descriptor budget and discipline

- **~10 descriptors is a fine target, not a hard cap.** The "cut everything past 7" rule traces to a single third-party guide and is not borne out by current practice; real style boxes routinely run richer.
- **Trim synonyms, not detail.** "Hard, punchy, aggressive, heavy 808s" is one descriptor wearing four hats. Pick the one that matters most and cut the rest.
- **Every descriptor must add distinct information.** If removing a word does not change what you expect to hear, remove it.

### 1.3 Hip-Hop Beat Vocabulary (use the real names)

Suno v6 was trained on licensed material from Warner, BMG and Believe, and it recognizes musician terminology. Use "808s," not "bass drum sound."

| Element | What to write |
|---|---|
| **Boom bap** | `dusty chopped soul sample`, `hard swung drums`, `deep upright-style bass`, `vinyl crackle` |
| **Trap** | `heavy 808 sub-bass with slides`, `fast hi-hat rolls`, `dark minor piano loop` |
| **Drill** | `sliding 808s`, `syncopated hi-hats`, `eerie melodic sample` |
| **Melodic rap** | `ambient guitar loop`, `rolling 808s`, `auto-tuned melodic vocal` |
| **Lo-fi hip-hop** | `mellow Rhodes chords`, `soft boom-bap drums`, `tape hiss`, `warm bass` |
| **Memphis / chopped & screwed** | `chopped vocal samples`, `screwed pitch`, `lo-fi 808s` |
| **Vocals** | `clear enunciation`, `rhythmic delivery`, `confident`, `upfront in the mix` |

**Key instruments to name:** kick, snare, hi-hats, 808 bass. For rap, the vocal sits upfront and the beat is the foundation — say so in the box.

**Tempo sanity check:** the genre-practices reference puts laid-back hip-hop around 70–100 BPM and energetic hip-hop around 100–140 BPM. Use that as a smell test, not a straitjacket.


## 2. Exclude Styles — The Only Reliable Negative Path

**v6 ignores prompt-level exclusions.** Inline "no autotune" inside the Style box is not a reliable filter — use the dedicated **Exclude Styles** field (Advanced Mode → More Options; 1,000 characters). There is no working inline fallback.

**Format:** bare elements, comma-separated. Write `autotune, heavy reverb`, **never** `no autotune`. The field is the negation; a "no" prefix gets pasted as written and wastes characters.

### 2.1 Hip-Hop Exclude Cheat Sheet

Pick only what the generation is actually threatening. Exclusions are **probabilistic, not a hard filter** — they shift the odds and cannot override a Style prompt that strongly implies the excluded thing.

| Problem you're hearing | Add to Exclude Styles |
|---|---|
| Unwanted auto-tune / pitch correction | `autotune, pitch correction, vocoder` |
| Beat too cluttered / melodic | `guitar, piano, choir, backing vocals` |
| Live / acoustic bleed in a trap or drill track | `live drums, acoustic drums` |
| EDM or pop crossover creep | `EDM drops, synth leads, four-on-the-floor` |
| Gospel / choir stacks in every chorus | `choir, gospel vocals, backing vocals` |
| Trap hi-hats invading a boom-bap track | `trap hi-hats, fast hi-hat rolls` |
| Vocal too wet / washed out | `heavy reverb, echo, delay` |
| Whiny or melodic delivery when you want raw bars | `falsetto, breathy vocals, singing` |
| Soft / ballad drift | `slow ballad, acoustic guitar, soft strings` |

**Genre-context defaults from the reference tables:** boom-bap often excludes `autotune, synths`; lo-fi excludes `live drums, electric guitar`; trap excludes `live instruments, acoustic guitar`. Treat these as starting sets, not obligations.

**Minimum viable exclude:** even if nothing applies, write the section header and `(none)` in your production notes so downstream tools can confirm the field was addressed rather than forgotten.


## 3. Sliders and Toggles

All slider positions below are on the **0.00–1.00 scale** (the API's `styleWeight` and `weirdnessConstraint` range). If your interface shows 0–100, read `0.70` as `70`.

### 3.1 Baseline Hip-Hop/Rap Settings

| Control | Hip-hop/rap baseline | Why |
|---|---|---|
| **Weirdness** | **0.15–0.30** | You want a dependable, head-nodding pocket, not odd chord moves. Low weirdness (0.00–0.30) is the predictable, hooky zone; raise to 0.40–0.55 only when deliberately hunting for a weird flip. |
| **Style Influence** | **0.70–0.90** | Genre purity. High influence (0.60–1.00) enforces the named drum sounds and vocal delivery hard; hip-hop prompts drift toward pop or EDM if you loosen this. |
| **Audio Influence** | **0.00–0.25** (only appears with reference audio) | Keep low unless doing a direct style transfer from an uploaded beat. Higher values pull the output toward the reference's actual melody and arrangement, not just its "feel". |
| **Variety** | **Off (0)** — always, when the Style box was engineered | At any setting above Off, Suno **rewrites and expands your style prompt** and diverges the two takes. Suno's own FAQ: reduce Variety to 0 to retain full control of style tags. **Note:** v6.1's default Variety setting is unpublished, so setting it Off explicitly is more important than on v6, where the default was known. |
| **Max Mode** | **On** for tracks over ~2:00, covers, Voices, or anything where vocal consistency matters | Uses 2× credits (20 per generation). Suno recommends it for longer songs, covers, style transfer, and steady vocals. Several users report the mix going muffled after roughly 2:30 on standard mode. |
| **Vocal Gender** | Set via the dedicated toggle, **not** the Exclude field | The Exclude field is for everything else about the vocal you don't want. |

### 3.2 Interaction Effects to Watch

- **High Style Influence + Low Weirdness** = the safest, most "on-label" hip-hop result. Default posture for album work.
- **Low Style Influence + High Weirdness** = fusion territory and happy accidents. Exploration only; expect off-genre bleed.
- **Lowering Style Influence can rebalance an overpowering Voice** that's over-processing the mix — try this before rewriting the prompt.
- **Variety above Off silently rewrites your engineered box.** If you raise it deliberately, state the reason in Production Notes. Otherwise treat Variety = Off as non-negotiable for engineered prompts.


## 4. Model Selection and the Two Controls That Override Everything

### 4.1 v6.1 vs v6.1-wild

- **v6.1** (flagship since 2026-12-14) — sticks to the plan; tighter adherence to bracketed cues, clearer vocals, cleaner stems with less bleed. **Default for all hip-hop requests**.
- **v6.1-wild** — wider sonic palette, more variety between takes, looser cue-following. Use only when the user explicitly asks for experimental or "out there" results.
- **v6-mini** — free tier; same prompt format, lower fidelity. Note the downgrade if the user is on it.

### 4.2 Two controls decide whether your prompt is used as written

1. **Variety** — at any setting above Off, Suno rewrites and expands the Style prompt. **Off whenever the box was engineered**.
2. **Max Mode** — On for anything longer than two minutes, covers, Voices, or vocal-consistency work. Costs double credits.

### 4.3 Advanced Mode only

The workflow is **Advanced Mode only**: finished lyrics in the Lyrics box, engineered Style box, settings from the track's Generation Settings table. Simple Mode treats typed lyrics as a seed and writes extra lines, and switching to Advanced does **not** carry the prompt across.

### 4.4 Bracketed cues (v6.1's real upgrade)

v6.1 follows bracketed production cues in the **Lyrics box** much more closely than earlier models — vocal switches, whispered-to-belted transitions, sudden drops, per-section performance notes. **Bracket cues belong in the Lyrics box, not the Style box.** Keep them short and concrete (2–5 words); a 25-word paragraph inside brackets clutters the arrangement.


## 5. Copy-Paste Hip-Hop Templates

### 5.1 Boom Bap (90s East Coast)

**Style:**
```
90s East Coast boom bap, 90 BPM, male rapper with calm conversational flow sitting slightly behind the beat, dusty chopped soul sample, hard swung drums, deep upright-style bass, vinyl crackle, dry vocal upfront, reflective
```
**Exclude:** `autotune, trap hi-hats, EDM drops, heavy reverb`

### 5.2 Dark Modern Trap

**Style:**
```
Dark modern trap, 140 BPM half-time, melodic male rapper with clipped phrasing and ad-libs at line ends, heavy 808 sub-bass with slides, fast hi-hat rolls, dark minor piano loop, punchy mix, menacing
```
**Exclude:** `acoustic guitar, choir, slow ballad, live drums`

### 5.3 Lo-Fi Hip-Hop (Instrumental)

**Style:**
```
Lo-fi hip hop, 82 BPM, mellow Rhodes chords, soft boom-bap drums, vinyl crackle, tape hiss, warm bass, cozy, instrumental
```
**Exclude:** `vocals, singing, harsh synths`
Leave the Lyrics box empty and toggle Instrumental on.

### 5.4 Melodic Trap

**Style:**
```
Melodic trap, rolling 808s, fast hi-hats, ambient guitar loop, auto-tuned male vocal switching between singing and rapping, moody, 140 BPM half-time feel
```
**Exclude:** `live drums, choir, acoustic folk`

### 5.5 Raw / No-Autotune Bars

**Style:**
```
Boom-bap hip-hop, 88 BPM, male rapper, clear enunciation, rhythmic confident delivery, 808 kick, crisp snare, dusty samples, lo-fi production, vocal upfront, gritty
```
**Exclude:** `autotune, pitch correction, vocoder, reverb, backing vocals`


## 6. Iteration Protocol

1. **Change one thing per generation.** Voice wrong → change only the vocal words. Beat wrong → change only the drum descriptors.
2. **Run two to four takes per change.** Defaults show up in some takes and not others.
3. **Keep Variety at 0 while testing** so Suno doesn't rewrite your Styles. Keep Personalize/My Taste off so past songs don't pull new ones back toward the same sound.
4. **Only raise Weirdness after the core sound is locked.** It multiplies variance; it does not fix a missing descriptor.
5. **If the output drifts off-genre, raise Style Influence before adding more style words.** Tightening adherence is cheaper than padding the prompt.


## 7. Quick Reference Card

| Question | Answer |
|---|---|
| Style box limit | 1,000 chars; aim for ~400–600 |
| Exclude Styles limit | 1,000 chars; bare elements, comma-separated, no "no" prefix |
| Tempo | Exactly one BPM number |
| Descriptors | ~10 distinct; trim synonyms, not detail |
| Artist names | Never — Suno actively filters and blocks them; prompt failures or unexpected results |
| Hip-hop Weirdness | 0.15–0.30 |
| Hip-hop Style Influence | 0.70–0.90 |
| Variety | Off (0) when the box was engineered |
| Max Mode | On for >2:00, covers, Voices, vocal consistency (2× credits) |
| Model | v6.1 default; v6.1-wild only for deliberate exploration |
| Negative prompts inline? | **No.** Dedicated Exclude Styles field only. |
| Bracketed cues | Lyrics box, not Style box |

**Hard rule on artist references:** Suno actively filters and blocks real artist/band names in style prompts; using them causes prompt failures or unexpected results. Translate the artist into **descriptors** — e.g. "Kendrick Lamar" → `conscious hip-hop, jazz samples, introspective, dynamic flow`; "Drake" → `melodic rap, R&B-infused, emotional, atmospheric`; "Kanye West" → `experimental hip-hop, soulful samples, genre-bending`; "MF DOOM" → `abstract lyrics, jazz samples, complex wordplay, masked villain`.

---

**What changed in this pass:** nothing structural. I confirmed the field limits, the Variety-rewrite rule, the Max Mode credit math, the slider bands, the bare-element Exclude format, the artist-name block, and the bracket-cue placement against current references. The only substantive addition is the explicit note that **v6.1's Variety default is unpublished**, which makes setting it Off deliberately a stronger requirement than it was on v6. The templates and baseline sliders are unchanged and remain supported by the genre-practices and creative-sliders references.
