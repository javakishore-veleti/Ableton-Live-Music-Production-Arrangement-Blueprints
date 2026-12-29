# Song 01 — A Lamp for Rama (రామునికి వెలిగించిన దీపం)

[← Parent arrangement](README.md) · [Full arrangement picture](arrangement_song_01.svg) · [Raga reference](../../Common/Images/Ragas/mohanam.svg) · [Tala reference](../../Common/Images/Talas/adi.svg)

> **Beginner route:** Work from **Step 1 to Step 10, in order**. Do not configure all effects first. Finish one track, listen, then add the next. **Appendices are optional reference**, not steps to complete before making music. This walkthrough is for **Ableton Live 12**, in **Arrangement View**, with the key example **Sa = C**.

## Your finished project

**Original Telugu lyrics**

**రామా నీ స్మృతితో వెలిగే నా దీపం**  
**మౌనపు గదిలో మెరిసే నీ రూపం**  
**దారి తప్పిన వేళ ధర్మమే నీ మాట**  
**చిన్న నా అడుగుకు నీ కరుణే బాట**  

**English meaning:** Remembering Rama lights a quiet room within the heart. The devotee asks for compassion to guide their small steps toward righteousness.

The words are newly written for this practice exercise; they are not quoted from a published song or traditional text. The verse is a creative lyric/poem, not a claim of a formally metered classical composition. Write your own tune instead of using a known song melody.

**Goal:** A quiet devotional 24-bar song at **72 BPM, 4/4** (~80 seconds before effect tails), with a Mohanam-inspired flute opening, your own voice or an optional lead sound, and gentle percussion. Adi tala is **8 quarter-note counts = two 4/4 bars** in this simplified exercise. We work in **one specific pitch key** for all instructions: **MIDI note 60 = Sa**; this often displays as **C3 in Ableton** (scientific middle C is C4). Use MIDI numbers if your octave labels differ.

![Song 01 arrangement timeline](arrangement_song_01.svg)

**What you do next after drawing the flute notes:** press **Space** to audition them alone; add the **tanpura, bell and pad** so bars 1–8 sound like a complete introduction; then follow the tracks in Step 6 to fill bars 9–24. Add effects **after** you can hear all sections.

## Step 1 — Save and configure your Live Set

1. Create a **New Live Set** and immediately **Save Live Set As** `01_A_Lamp_for_Rama.als` in a project folder.
2. Press **Tab** until **Arrangement View** shows horizontal tracks and bar numbers across the top. Set **Tempo 72**, **Time Signature 4/4** and turn on the metronome only while entering beats.
3. Zoom so you see **bars 1–25** (bar 25 is the end boundary after 24 completed bars). Add locators by right-clicking the ruler at **1, 9, 17, 21, 25**; name them **Invocation, Shloka, Elevation, Resolve, End**. A bar position such as `3.1.1` means bar 3, beat 1, first sixteenth-note subdivision.
4. **Save.** Do not add EQ or Compressor yet.

**Checkpoint:** Playback is at 72 BPM and you can see bar 1 through bar 25.

## Step 2 — Create exactly these tracks and load sounds

For this reproducible lesson, **every instrumental part is a MIDI track; only a microphone-recorded vocal is an Audio track.** You do **not** need to create both an Audio and MIDI track for the same flute sound.

| # | Track name | Type | Instrument / source to load |
|---:|---|---|---|
| 1 | Tanpura | **MIDI** | A sustaining tanpura/drone preset, or Simpler Classic with your authorized sustained drone |
| 2 | Temple bells | **MIDI** | Simpler One-Shot with bell hit (or bell Drum Rack pad) |
| 3 | Ambient pad | **MIDI** | Drift / sustained pad preset |
| 4 | Bansuri | **MIDI** | **Your Indian Flute instrument/preset**; do *not* add a second Simpler if it already makes sound |
| 5 | Lead chant | **Audio** | Your own voice via microphone; if no mic, use a separate MIDI track with a lead sound *instead* |
| 6 | Veena replies | **MIDI** | Veena or plucked-string preset |
| 7 | Orchestral strings | **MIDI** | Sustaining string ensemble |
| 8 | Cello bass | **MIDI** | Cello/bass instrument |
| 9 | Mridangam | **MIDI** | Drum Rack or drum instrument with low and high strikes |
| 10 | Timpani | **MIDI** | Timpani instrument or sampler |

To add an instrumental track choose **Create → Insert MIDI Track** (macOS **Cmd+Shift+T**, Windows **Ctrl+Shift+T**), name it, and **drag the instrument from the Browser onto it**. Press a piano key in the note editor or use the computer MIDI keyboard to make sure it sounds. Create **one Audio track** for your microphone using **Create → Insert Audio Track** (macOS **Cmd+T**, Windows **Ctrl+T**). Avoid creating empty Audio clips for MIDI instruments.

**Checkpoint:** Ten named tracks, each source plays when auditioned; the only microphone Audio track is Lead chant. If you don't yet have 10 matching sounds, complete the Bansuri and introduction tracks first; you can use basic built-in substitutes.

## Step 3 — Make the Bansuri MIDI clip at bars 3–8

You already started this: verify it, then continue. **Bars 1–2 contain no flute.**

1. On **Bansuri**, select in the Arrangement timeline from **3.1.1 to 9.1.1**. Choose **Create → Insert MIDI Clip** (macOS **Cmd+Shift+M**, Windows **Ctrl+Shift+M**). This creates a **six-bar MIDI clip**, not six separate Audio clips.
2. Double-click its clip body to open the **piano roll**. Right-click empty note-editor space → **Fixed Grid → 1/8**. A quarter note spans **two** grid cells; a half note **four**; an eighth note **one**.
3. Use the diagram and table. Place every note on the correct pitch row; drag its right edge to the stated duration. Enter its velocity from the MIDI velocity lane. **Velocity 70 is not −70 dB**.
4. If `C3` does not correspond to MIDI note 60 on your system, use the MIDI numbers in parentheses. This exercise uses **MIDI pitches 62, 64, 67, 69 and 72**, not all notes between C2 and B3.

![Bansuri MIDI piano roll: bars 3–8](flute_bars_03_to_08.svg)

| Bar | Beat / placement | Pitch as shown in Live (MIDI #) | Duration | Velocity |
|---|---|---|---|---:|
| 3 | 1 | D3 (62) | 1/4 = 1 beat | 70 |
| 3 | 2 | E3 (64) | 1/4 = 1 beat | 74 |
| 3 | 3 | G3 (67) | 1/2 = 2 beats | 82 |
| 4 | 1 | A3 (69) | 1/4 = 1 beat | 80 |
| 4 | 2 | G3 (67) | 1/8 = 0.5 beat | 74 |
| 4 | 2& | E3 (64) | 1/8 = 0.5 beat | 68 |
| 4 | 3 | D3 (62) | 1/2 = 2 beats | 65 |
| 5 | 1 | E3 (64) | 1/2 = 2 beats | 72 |
| 5 | 3 | G3 (67) | 1/4 = 1 beat | 78 |
| 5 | 4 | A3 (69) | 1/4 = 1 beat | 81 |
| 6 | 1 | G3 (67) | 1/2 = 2 beats | 77 |
| 6 | 3 | E3 (64) | 1/4 = 1 beat | 70 |
| 6 | 4 | D3 (62) | 1/4 = 1 beat | 64 |
| 7 | 1 | G3 (67) | 1/4 = 1 beat | 76 |
| 7 | 2 | A3 (69) | 1/4 = 1 beat | 82 |
| 7 | 3 | C4 (72) | 1/2 = 2 beats | 85 |
| 8 | 1 | A3 (69) | 1/4 = 1 beat | 75 |
| 8 | 2 | G3 (67) | 1/4 = 1 beat | 71 |
| 8 | 3 | E3 (64) | 1/2 = 2 beats | 63 |

**Checkpoint:** Solo the Bansuri and play from bar 3. Every bar contains four beats of note duration; no MIDI flute notes are placed at bars 1–2. If the notes sustain incorrectly, inspect your Indian Flute preset's note release/one-shot settings; do not compensate by changing the written note lengths.

## Step 4 — Complete the opening: Tanpura, bell and pad

**Now that the flute sounds, this is the next real task.** Add these in this sequence, auditioning after each.

1. **Tanpura:** Insert a MIDI clip from **1.1.1 through 25.1.1** (or several adjacent sustained clips if your instrument needs retriggering). For a simple beginning, enter **C3 (MIDI 60), velocity 55** as a long drone across the entire piece. A traditional drone can later include Pa; this single Sa is sufficient to practice. If your *tanpura preset* naturally plucks and fades, repeat an appropriate sustained/repeating sample instead of assuming an impossible 24-bar sample sustain.
2. **Temple bells:** Insert three short MIDI clips or notes: **1.1.1**, **9.1.1**, **23.1.1**. Enter **C3 (60), 1/8 length** at velocities **60, 65, 57**, respectively, if using a bell Simpler mapped to MIDI 60. If your bell is assigned another Drum Rack note, enter **that pad's pitch**. Set Simpler to **One-Shot / Trigger** so a short MIDI note lets the bell ring naturally.
3. **Ambient pad:** Insert a MIDI clip over **2.1.1–9.1.1**. Draw **C3 (60), velocity 52** as a sustained note or repeatable long phrases. Add another clip **17.1.1–25.1.1** with similarly sparse sustained C notes. Start with one pitch; this pad should never bury the flute.
4. Press **Space**, listen to **bars 1–8**. Expected order: **bar 1 drone + bell**, **bar 2 pad joins**, **bar 3 flute starts**. Reduce the pad and drone faders until the flute is clearly audible.

**Checkpoint:** The eight-bar introduction now plays start to finish with no missing instruments or unwanted overlaps. **Save the Set.**

## Step 5 — Plan the rest of the song before entering more notes

There are four sections, no guesswork about where things start:

| Section | Bars | Main activity |
|---|---|---|
| Invocation | **1–8** | Tanpura, bell, pad, Bansuri flute |
| Shloka | **9–16** | Vocal lines 1–2, strings, gentle mridangam; veena replies at bars 12, 16; bass joins at 13 |
| Elevation | **17–20** | Vocal line 3, pad/strings/bass, mridangam; timpani at 17 and 19; veena reply at 20 |
| Resolve | **21–24** | Vocal line 4, sustained strings/pad, soft mridangam through bar 23; bell at 23, flute/veena reply at 24 |

![Parent blueprint arrangement](arrangement.png)

## Step 6 — Enter or record the remaining tracks, one at a time

Use the **following order**. The note examples in this table are **new, simple practice parts** to make the arrangement reproducible—not a transcription or an authoritative performance of Mohanam. Each `(x)` after a pitch below is its MIDI note number; `C3(60)` is not a note duration. Use **Fixed Grid 1/8** on melodic MIDI tracks and **1/4 or 1/8** for drum attacks.

| Order | Track / clip regions | Exact beginner entry to try |
|---:|---|---|
| 1 | **Bansuri** | MIDI · Indian Flute preset or Simpler · exact 19 notes from the table below, six bars 3–8. No notes in bars 1–2. Later two single short reply notes at 16.4.1 (G3, eighth, 67) and 24.3.1 (E3, quarter, 60). |
| 2 | **Lead chant** | Audio · microphone-recorded voice · lines 1–2 sung during 9–16, line 3 during 17–20, line 4 during 21–24. Sing phrases to the draft notation or use it for practice; no mandatory MIDI note clips on an Audio track. |
| 3 | **Veena replies** | MIDI · veena/plucked-string preset or Simpler Classic · 1-bar response at bar 12: G3(1 beat, 75), E3(1 beat, 67), D3(2 beats, 61). Repeat at bars 16, 20, 24 with changed final velocity for expression (e.g. 60/64/56). |
| 4 | **Orchestral strings** | MIDI · sustained string ensemble · hold C3(60) at bars 9–12, G3(67) at 13–16, C3(60) at 17–20, E3(64) at 21–24. Four notes, each four 4/4 bars, velocity 55–65. Use long-sustain patch. |
| 5 | **Cello bass** | MIDI · cello/bass instrument · low C2 (48) at bars 13–16, G2 (55) at 17–20, C2 (48) at 21–24, each 4 bars, velocities 65/69/60. If low register isn't playable in your instrument, use an octave supported by that preset. |
| 6 | **Mridangam** | MIDI · Drum Rack/Drum Sampler with legally usable hits · for bars 9–23, 1-bar repeating groove: low hit beat 1 vel 85, high hit beat 2 vel 65, low hit beat 3 vel 78, high hit beat 4 vel 62. Drum Rack pitch depends on pad mapping: **use the notes assigned to your actual low/high pads**, not arbitrary C3. Reduce velocities at 21–23. |
| 7 | **Timpani** | MIDI · pitched sampled drum or Drum Rack · three single hits, 9.1.1 vel 72, 17.1.1 vel 86, 19.1.1 vel 78. Select instrument/pad's playable note. Let it decay and don't loop every bar. |

**For long notes:** One quarter note = 1 beat; one half note = 2 beats; a whole note = 4 beats. A **four-bar held note** equals 16 quarter-note beats if the instrument sustains that long. **Do not** use the flute's melodic note table for pad, drum or vocal tracks.

**Voice workflow:** Arm the `Lead chant` Audio track, choose your microphone input, check the meter without clipping, and record the first two lyric lines somewhere within **bars 9–16**. Record line 3 in **17–20**, line 4 in **21–24**. The original reference staff below gives a *melodic draft* but is **not a pre-aligned recording timeline**. Listen and alter syllable spacing rather than forcing each Telugu word to fit one note. If no mic, use a MIDI lead instrument and the draft pitches instead.

### Optional staff reference for the four lyric lines

![Original draft vocal melody sheet](melody_song_01.svg)

The following are **scientific octave** pitches (scientific **C4 = MIDI 60 = typical Live C3**); each parenthesized number here is **duration in beats**, not MIDI pitch number:

- **Lyric line 01:** `D4(1) E4(1) D4(1) E4(1) / G4(1) A4(1) G4(0.5) E4(0.5) G4(1) / E4(0.5) D4(1) E4(0.5) E4(1) Rest(1)`
- **Lyric line 02:** `C4(1) C4(1) D4(0.5) D4(0.5) E4(1) / G4(1) A4(1) A4(1) C5(1) / A4(1) G4(1) E4(1) Rest(1)`
- **Lyric line 03:** `A4(1) G4(1) E4(2) / G4(1) G4(0.5) A4(1) G4(1) E4(0.5) / E4(0.5) G4(0.5) E4(1) G4(1) Rest(1)`
- **Lyric line 04:** `E4(1) G4(1) A4(1) C5(0.5) A4(0.5) / G4(0.5) A4(0.5) G4(0.5) E4(0.5) G4(1) E4(1) / D4(1) C4(1) C4(1) Rest(1)`

This staff is an optional phrasing reference and does not replace the exact **Bansuri** table in Step 3. Before recording, fit the verse naturally across the allotted bars; it is fine to repeat or extend parts of a phrase.

**Checkpoint:** You can hear all four sections without clipping. Save the Set.

## Step 7 — Set levels and panning BEFORE complex effects

1. Listen from bars **1–24** with all tracks on. Reduce faders so the **lead voice** (or substitute lead) and Bansuri remain audible. Start quietly: Tanpura ~**−24 dB**, Bansuri ~**−14 dB**, Pad ~**−23 dB**, vocal ~**−10 dB**, strings ~**−21 dB**, mridangam lower than the voice. These are **fader starting points**, *not* input peak targets or mandatory settings.
2. Pan Bansuri slightly right (**15R**) and Veena left (**15L**); keep vocal, bass, tanpura and main percussion near center. Compare stereo and mono by ear.
3. If the Main meter clips, reduce source track volumes together. There is no need for Limiter or master compression yet.

**Checkpoint:** The arrangement is musically understandable with **all audio effects bypassed**.

## Step 8 — Add instrument and audio effects, one track at a time

Only now start the detailed device settings. **For each MIDI instrument the signal flow is MIDI effects → instrument → audio effects**. Audio tracks skip the MIDI/instrument portion.

1. Open **Appendix A** for the specific track. First tune/sustain the loaded instrument; if you already have an **Indian Flute preset**, **keep it**. Do **not** replace it with a second Simpler just to follow a recipe intended for a raw flute sample.
2. On **Bansuri**, add **EQ Eight** after the instrument: low cut near **120 Hz**, optional bell **260 Hz, −2 dB, Q 1.10**. Compare bypassed/on. For a Simpler flute sample, try **Attack 24 ms, Decay 230 ms, Sustain 82%, Release 150 ms**; for an Indian Flute plugin, adjust only if comparable controls exist, and leave its natural articulation intact.
3. If needed, add **Compressor** after EQ: Bansuri **2:1**, Attack **18 ms**, Release **130 ms**; adjust Threshold to around **1–3 dB gain reduction**, not blindly to the guide's numerical threshold. On a voice, try **3:1**, Attack **12 ms**, Release **100 ms**, around **2–4 dB** reduction on louder words.
4. Use your ears to identify problems **before** adding more devices. If the sound is already clear, leave the effect off. **Velocity MIDI effect is optional**: keep its Random at **0** and avoid velocity remapping while following the exact note-velocity chart.
5. Repeat for each other active track using the appendix if necessary. **Save.**

**Checkpoint:** Effects help the arrangement without changing the written notes or overwhelming the devotional mood.

## Step 9 — Add reverb and a simple fade (optional)

1. Create a **Return Track A** with **Reverb 100% Wet**, Decay about **2.5 seconds**. Start with small sends from flute, veena and vocal; turn down the return if it becomes muddy. An optional **Return Track B** can hold Delay, but you do not need it to finish this first song.
2. Show automation (**A** if no typing/keyboard capture interferes). On Tanpura, fade up gently over **bar 1** and fade the ending down near **bar 24**. Do not automate everything at once.
3. Listen from **bar 1** through the final reverb tail and verify the bell at bar 23 and flute/veena at bar 24 have room to ring.

**Checkpoint:** The song has a distinct beginning, a vocal middle and an ending.

## Step 10 — Export and verify

1. Save the Live Set. Select the full arrangement **1.1.1 through 25.1.1**. Because reverb tails may extend past the last bar, optionally extend the export range slightly beyond 25.1.1.
2. Open **File → Export Audio/Video**. Choose **Main/Master**, **WAV**, **44.1 or 48 kHz**, **24-bit** if offered. Normalization **Off** for a mix you want to keep editing; dithering **Off** for a 24-bit work export.
3. Play the exported WAV from beginning to end outside Live. Check the flute opening, vocal line changes, bell, ending tail, and absence of clipping. Keep the WAV and **.als** project together.
4. Only after completing this export move to another Song README; for this first tutorial **do not start mastering experiments before the arrangement is audible**.

**Done means:** 24 bars arranged, clear flute in bars 3–8, drone from bar 1, vocal/lead from bar 9, controlled dynamics, and a finished audio export.

---

## Reference appendix (consult only when needed)

### Appendix A — Detailed device settings for each track

> These are suggested *starting points*, not tested presets. If the loaded instrument has its own envelope, oscillators and effects, you may not see the same controls as Simpler/Drift. Use what your instrument actually provides. On real Audio tracks do not insert MIDI instruments. For more background see the [shared device guide](../../Common/Ableton_Device_Guide.md).

#### Tanpura

**Source / device order:** Simpler Classic — own/authorized single tanpura or drone string sample. `Velocity → Simpler → Utility → EQ Eight → Compressor (only if needed) → Utility`.
- **MIDI effect:** Drag **Velocity** before the instrument. Set Out Low 42, Out Hi 72, Random 2 (set Random 0 when exact accents matter); default input range. Draw most notes in the middle of the range, accent deliberately. Set instrument velocity-to-volume response (Vel > Vol in Drift or Simpler if exposed; for Drum Rack set each pad) to about 35% for melodic sounds, 60% for drums; audition quiet and loud hits. Use clip note lengths to preserve the written phrases. Do not quantize bends or add Scale/Chord to force the raga.
- **Instrument:** Drag Simpler onto the MIDI track and drop a single isolated authorized note sample into it; choose Classic.
- **Tune / envelope:** Check the source pitch with Tuner (or known recorded pitch), set Simpler Transp/Detune so a MIDI 60 test plays scientific C4 before transposing to your Sa (for an unpitched texture, tune by ear). In Controls use amp envelope Attack 5 ms; Decay 780 ms; Sustain 60% (~-4.4 dB if level is shown in dB); Release 650 ms. Enable low-pass filter, 12 dB/oct if selectable, Freq 5000 Hz, Res about 10% / low resonance. Keep Loop off initially; enable a short crossfaded sustain loop only if a clean loop point is available. A single note sample may not have realistic articulation across a wide pitch range; record or use a multisample for realism. Samples do not have synth oscillators; their recorded tone is the source.
- **Performance:** Play a quiet repeated Sa, optionally Pa or the tonic-compatible drone pitch used by the raga tradition; avoid automatic chord generation. Keep the tonic stable when notes move.
- **Audio effects:** First Utility: set Gain so a strong passage peaks roughly −18 to −12 dBFS before EQ (adjust by meter, no universal input Gain). EQ Eight: Band 1 low cut 45 Hz, 12 dB/oct, Q ~0.71; Band 2 bell 240 Hz, -2 dB, Q 1.00; other bands off. Bypass the cut if it removes needed body. Compressor: Threshold -21 dB, Ratio 1.5:1, Attack 30 ms, Release 230 ms, Dry/Wet 100%, Makeup off, output/makeup 0 dB initially; adjust threshold to about 0–2 dB gain reduction on louder passages, or bypass for an already stable/natural sound. Final Utility Gain 0 dB, Width 100%; level-match to bypass and keep the better sound.
- **Optional MIDI Pitch:** Insert Pitch before Velocity; start at 0 st. Audition −12 st only if moving the full phrase down one octave makes musical sense (check sample register and the fundamental with Tuner), then restore 0 st if bass becomes muddy. Never introduce non-raga scale notes.
- **Mixer starting position:** track fader -24 dB; Pan 0 (center); Send A -24 dB; Send B −∞ (off) (post-fader). Solo to set input, then listen with the full arrangement; pan and fader values are starting offsets, not peak targets.

#### Bansuri

**Source / device order:** Simpler Classic — isolated flute/bansuri sustain. `Velocity → Simpler → Utility → EQ Eight → Compressor (only if needed) → Utility`.
- **MIDI effect:** Drag **Velocity** before the instrument. Set Out Low 48, Out Hi 91, Random 3 (set Random 0 when exact accents matter); default input range. Draw most notes in the middle of the range, accent deliberately. Set instrument velocity-to-volume response (Vel > Vol in Drift or Simpler if exposed; for Drum Rack set each pad) to about 35% for melodic sounds, 60% for drums; audition quiet and loud hits. Use clip note lengths to preserve the written phrases. Do not quantize bends or add Scale/Chord to force the raga.
- **Instrument:** Drag Simpler onto the MIDI track and drop a single isolated authorized note sample into it; choose Classic.
- **Tune / envelope:** Check the source pitch with Tuner (or known recorded pitch), set Simpler Transp/Detune so a MIDI 60 test plays scientific C4 before transposing to your Sa (for an unpitched texture, tune by ear). In Controls use amp envelope Attack 24 ms; Decay 230 ms; Sustain 82% (~-1.7 dB if level is shown in dB); Release 150 ms. Enable low-pass filter, 12 dB/oct if selectable, Freq 8500 Hz, Res about 10% / low resonance. Keep Loop off initially; enable a short crossfaded sustain loop only if a clean loop point is available. A single note sample may not have realistic articulation across a wide pitch range; record or use a multisample for realism. Samples do not have synth oscillators; their recorded tone is the source.
- **Performance:** Use the original phrase sheet above as a starting point and leave room for other lead/voice tracks. Adjust fine pitch, glides, ornament and note overlap by ear; the single-sample version is a sketch, not authentic instrumental phrasing.
- **Audio effects:** First Utility: set Gain so a strong passage peaks roughly −18 to −12 dBFS before EQ (adjust by meter, no universal input Gain). EQ Eight: Band 1 low cut 120 Hz, 12 dB/oct, Q ~0.71; Band 2 bell 260 Hz, -2 dB, Q 1.10; other bands off. Bypass the cut if it removes needed body. Compressor: Threshold -20 dB, Ratio 2:1, Attack 18 ms, Release 130 ms, Dry/Wet 100%, Makeup off, output/makeup 0 dB initially; adjust threshold to about 1–3 dB gain reduction on louder passages, or bypass for an already stable/natural sound. Final Utility Gain 0 dB, Width 100%; level-match to bypass and keep the better sound.
- **Mixer starting position:** track fader -14 dB; Pan 15R; Send A -17 dB; Send B -26 dB (post-fader). Solo to set input, then listen with the full arrangement; pan and fader values are starting offsets, not peak targets.

#### Temple bells

**Source / device order:** Simpler One-Shot — isolated bell or chime hit (Trigger). `Velocity → Simpler → Utility → EQ Eight → Compressor (only if needed) → Utility`.
- **MIDI effect:** Drag **Velocity** before the instrument. Set Out Low 46, Out Hi 88, Random 3 (set Random 0 when exact accents matter); default input range. Draw most notes in the middle of the range, accent deliberately. Set instrument velocity-to-volume response (Vel > Vol in Drift or Simpler if exposed; for Drum Rack set each pad) to about 35% for melodic sounds, 60% for drums; audition quiet and loud hits. Use clip note lengths to preserve the written phrases. Do not quantize bends or add Scale/Chord to force the raga.
- **Instrument:** Drop an isolated authorized hit into Simpler; set One-Shot, Trigger; play its original pitch (MIDI 60 by default), tune pitched hits if required.
- **Transient / tail:** On each Simpler One-Shot, trim Start/End to clean edges, Fade In 1–3 ms, Fade Out 30 ms for short drums or 150 ms for long bells/impacts if truncating; leave a natural tail when possible. One-Shot has fades rather than a full classic ADSR. For a shaped alternative, choose Classic, Loop off and set Attack 2 ms; Decay 850 ms; Sustain 20% (~-14.0 dB if level is shown in dB); Release 450 ms. No synthesized oscillators for this sampled source.
- **Performance:** Trigger only at marked accents; let reverberation decay across the boundaries. Do not duplicate the sample on every beat.
- **Audio effects:** First Utility: set Gain so a strong passage peaks roughly −18 to −12 dBFS before EQ (adjust by meter, no universal input Gain). EQ Eight: Band 1 low cut 135 Hz, 12 dB/oct, Q ~0.71; Band 2 bell 3300 Hz, -2 dB, Q 1.30; other bands off. Bypass the cut if it removes needed body. Compressor: Threshold -21 dB, Ratio 1.5:1, Attack 25 ms, Release 160 ms, Dry/Wet 100%, Makeup off, output/makeup 0 dB initially; adjust threshold to about 0–2 dB gain reduction on louder passages, or bypass for an already stable/natural sound. Final Utility Gain 0 dB, Width 100%; level-match to bypass and keep the better sound.
- **Mixer starting position:** track fader -22 dB; Pan 22R; Send A -17 dB; Send B −∞ (off) (post-fader). Solo to set input, then listen with the full arrangement; pan and fader values are starting offsets, not peak targets.

#### Ambient pad

**Source / device order:** Drift — subtractive synth pad. `Velocity → Drift → Utility → EQ Eight → Compressor (only if needed) → Utility`.
- **MIDI effect:** Drag **Velocity** before the instrument. Set Out Low 40, Out Hi 80, Random 3 (set Random 0 when exact accents matter); default input range. Draw most notes in the middle of the range, accent deliberately. Set instrument velocity-to-volume response (Vel > Vol in Drift or Simpler if exposed; for Drum Rack set each pad) to about 35% for melodic sounds, 60% for drums; audition quiet and loud hits. Use clip note lengths to preserve the written phrases. Do not quantize bends or add Scale/Chord to force the raga.
- **Instrument / oscillators:** Drag Drift from Instruments onto the MIDI track; start with the default device. Osc 1 Triangle, octave 0, mixer −12 dB; Osc 2 Saw, octave 0, mixer −19 dB; Detune +0.03 st if available (3 cents), otherwise 0 st; Noise off; Poly, 6 voices; oscillator filter-routing arrows on; Type I LP; Res 10%; modulation off initially (try LFO sine Rate 0.20 Hz to filter with very small Mod amount only after balancing).
- **Envelope / filter:** In Env 1 use Attack 440 ms; Decay 780 ms; Sustain 72% (~-2.9 dB if level is shown in dB); Release 1100 ms. Set Freq 2400 Hz (or nearest readable value); use the resonance setting above, leave envelope and other modulation depth at 0 initially. Play your Sa to tune and compare.
- **Performance:** Start with held Sa or raga-compatible sparse notes; leave the lead register open. Do not force Western chord progressions on a raga.
- **Audio effects:** First Utility: set Gain so a strong passage peaks roughly −18 to −12 dBFS before EQ (adjust by meter, no universal input Gain). EQ Eight: Band 1 low cut 145 Hz, 12 dB/oct, Q ~0.71; Band 2 bell 350 Hz, -2 dB, Q 1.00; other bands off. Bypass the cut if it removes needed body. Compressor: Threshold -21 dB, Ratio 1.5:1, Attack 35 ms, Release 220 ms, Dry/Wet 100%, Makeup off, output/makeup 0 dB initially; adjust threshold to about 0–2 dB gain reduction on louder passages, or bypass for an already stable/natural sound. Final Utility Gain 0 dB, Width 100%; level-match to bypass and keep the better sound.
- **Optional Auto Filter:** Insert after Compressor and before final Utility. Select a clean low-pass 12 dB/oct, cutoff 4200 Hz (2200 Hz for dark textures), resonance low (~10%), LFO and envelope modulation off. Bypass by default; automate cutoff upward during an active transition and restore it when the melody enters. Do not layer a second filter just because it is available.
- **Optional color:** Insert Saturator (Analog Clip) before the final Utility, Drive +1 dB, Output −1 dB, Dry/Wet 25%; bypass if there is no audible improvement. For stronger coloration audition +2 dB only at reduced output.
- **Mixer starting position:** track fader -23 dB; Pan 0 (center); Send A -17 dB; Send B -32 dB (post-fader). Solo to set input, then listen with the full arrangement; pan and fader values are starting offsets, not peak targets.

#### Lead chant

**Source / device order:** Audio — record your own vocal or authorized singer. `Utility → EQ Eight → Compressor (only if needed) → Utility`.
- **Build:** Create an Audio track, select your mic/interface input, monitor Auto while armed (or Off if direct monitoring). Record dry, at a comfortable distance; peaks around −18 to −10 dBFS, no clipping; keep each take separate. Edit breaths gently; use 5–15 ms clip fades only at edit edges. No MIDI effect, oscillator or ADSR on a recorded vocal.
- **Audio effects:** First Utility: set Gain so a strong passage peaks roughly −18 to −12 dBFS before EQ (adjust by meter, no universal input Gain). EQ Eight: Band 1 low cut 80 Hz, 12 dB/oct, Q ~0.71; Band 2 bell 280 Hz, -2 dB, Q 1.10; other bands off. Bypass the cut if it removes needed body. Compressor: Threshold -19 dB, Ratio 3:1, Attack 12 ms, Release 100 ms, Dry/Wet 100%, Makeup off, output/makeup 0 dB initially; adjust threshold to about 2–4 dB gain reduction on louder passages, or bypass for an already stable/natural sound. Final Utility Gain 0 dB, Width 100%; level-match to bypass and keep the better sound.
- **Optional vocal cleanup:** If sibilance is harsh, add an EQ Eight bell at 6500 Hz, −1.5 dB, Q 2.0 and A/B; this is a fixed correction, not a true de-esser. Lower individual harsh syllables with clip gain rather than removing all consonants.
- **Mixer starting position:** track fader -10 dB; Pan 0 (center); Send A -19 dB; Send B -25 dB (post-fader). Solo to set input, then listen with the full arrangement; pan and fader values are starting offsets, not peak targets.

#### Veena replies

**Source / device order:** Simpler Classic — isolated plucked-string note. `Velocity → Simpler → Utility → EQ Eight → Compressor (only if needed) → Utility`.
- **MIDI effect:** Drag **Velocity** before the instrument. Set Out Low 52, Out Hi 98, Random 5 (set Random 0 when exact accents matter); default input range. Draw most notes in the middle of the range, accent deliberately. Set instrument velocity-to-volume response (Vel > Vol in Drift or Simpler if exposed; for Drum Rack set each pad) to about 35% for melodic sounds, 60% for drums; audition quiet and loud hits. Use clip note lengths to preserve the written phrases. Do not quantize bends or add Scale/Chord to force the raga.
- **Instrument:** Drag Simpler onto the MIDI track and drop a single isolated authorized note sample into it; choose Classic.
- **Tune / envelope:** Check the source pitch with Tuner (or known recorded pitch), set Simpler Transp/Detune so a MIDI 60 test plays scientific C4 before transposing to your Sa (for an unpitched texture, tune by ear). In Controls use amp envelope Attack 3 ms; Decay 520 ms; Sustain 22% (~-13.2 dB if level is shown in dB); Release 220 ms. Enable low-pass filter, 12 dB/oct if selectable, Freq 7000 Hz, Res about 10% / low resonance. Keep Loop off for natural plucks/strikes; change duration against actual sample decay. Samples do not have synth oscillators; their recorded tone is the source.
- **Performance:** Use the original phrase sheet above as a starting point and leave room for other lead/voice tracks. Adjust fine pitch, glides, ornament and note overlap by ear; the single-sample version is a sketch, not authentic instrumental phrasing.
- **Audio effects:** First Utility: set Gain so a strong passage peaks roughly −18 to −12 dBFS before EQ (adjust by meter, no universal input Gain). EQ Eight: Band 1 low cut 95 Hz, 12 dB/oct, Q ~0.71; Band 2 bell 330 Hz, -2 dB, Q 1.20; other bands off. Bypass the cut if it removes needed body. Compressor: Threshold -19 dB, Ratio 2:1, Attack 22 ms, Release 110 ms, Dry/Wet 100%, Makeup off, output/makeup 0 dB initially; adjust threshold to about 1–3 dB gain reduction on louder passages, or bypass for an already stable/natural sound. Final Utility Gain 0 dB, Width 100%; level-match to bypass and keep the better sound.
- **Mixer starting position:** track fader -14 dB; Pan 15L; Send A -19 dB; Send B -29 dB (post-fader). Solo to set input, then listen with the full arrangement; pan and fader values are starting offsets, not peak targets.

#### Orchestral strings

**Source / device order:** Simpler Classic — sustained ensemble string sample or installed string Instrument Rack. `Velocity → Simpler → Utility → EQ Eight → Compressor (only if needed) → Utility`.
- **MIDI effect:** Drag **Velocity** before the instrument. Set Out Low 42, Out Hi 82, Random 3 (set Random 0 when exact accents matter); default input range. Draw most notes in the middle of the range, accent deliberately. Set instrument velocity-to-volume response (Vel > Vol in Drift or Simpler if exposed; for Drum Rack set each pad) to about 35% for melodic sounds, 60% for drums; audition quiet and loud hits. Use clip note lengths to preserve the written phrases. Do not quantize bends or add Scale/Chord to force the raga.
- **Instrument:** Use an installed suitable preset if available; for the exact envelope exercise below, load a legally obtained single note into Simpler Classic instead. Do not assume a preset name or all controls exist in every edition.
- **Tune / envelope:** Check the source pitch with Tuner (or known recorded pitch), set Simpler Transp/Detune so a MIDI 60 test plays scientific C4 before transposing to your Sa (for an unpitched texture, tune by ear). In Controls use amp envelope Attack 150 ms; Decay 400 ms; Sustain 80% (~-1.9 dB if level is shown in dB); Release 600 ms. Enable low-pass filter, 12 dB/oct if selectable, Freq 6500 Hz, Res about 10% / low resonance. Keep Loop off initially; enable a short crossfaded sustain loop only if a clean loop point is available. A single note sample may not have realistic articulation across a wide pitch range; record or use a multisample for realism. Samples do not have synth oscillators; their recorded tone is the source.
- **Performance:** Start with held Sa or raga-compatible sparse notes; leave the lead register open. Do not force Western chord progressions on a raga.
- **Audio effects:** First Utility: set Gain so a strong passage peaks roughly −18 to −12 dBFS before EQ (adjust by meter, no universal input Gain). EQ Eight: Band 1 low cut 135 Hz, 12 dB/oct, Q ~0.71; Band 2 bell 300 Hz, -2 dB, Q 1.00; other bands off. Bypass the cut if it removes needed body. Compressor: Threshold -21 dB, Ratio 1.5:1, Attack 30 ms, Release 200 ms, Dry/Wet 100%, Makeup off, output/makeup 0 dB initially; adjust threshold to about 0–2 dB gain reduction on louder passages, or bypass for an already stable/natural sound. Final Utility Gain 0 dB, Width 100%; level-match to bypass and keep the better sound.
- **Mixer starting position:** track fader -21 dB; Pan 0 (center); Send A -17 dB; Send B −∞ (off) (post-fader). Solo to set input, then listen with the full arrangement; pan and fader values are starting offsets, not peak targets.

#### Cello bass

**Source / device order:** Simpler Classic — isolated bass-guitar/upright or cello-bass note. `Velocity → Simpler → Utility → EQ Eight → Compressor (only if needed) → Utility`.
- **MIDI effect:** Drag **Velocity** before the instrument. Set Out Low 55, Out Hi 95, Random 3 (set Random 0 when exact accents matter); default input range. Draw most notes in the middle of the range, accent deliberately. Set instrument velocity-to-volume response (Vel > Vol in Drift or Simpler if exposed; for Drum Rack set each pad) to about 35% for melodic sounds, 60% for drums; audition quiet and loud hits. Use clip note lengths to preserve the written phrases. Do not quantize bends or add Scale/Chord to force the raga.
- **Instrument:** Drag Simpler onto the MIDI track and drop a single isolated authorized note sample into it; choose Classic.
- **Tune / envelope:** Check the source pitch with Tuner (or known recorded pitch), set Simpler Transp/Detune so a MIDI 60 test plays scientific C4 before transposing to your Sa (for an unpitched texture, tune by ear). In Controls use amp envelope Attack 8 ms; Decay 420 ms; Sustain 66% (~-3.6 dB if level is shown in dB); Release 130 ms. Enable low-pass filter, 12 dB/oct if selectable, Freq 2700 Hz, Res about 10% / low resonance. Keep Loop off initially; enable a short crossfaded sustain loop only if a clean loop point is available. A single note sample may not have realistic articulation across a wide pitch range; record or use a multisample for realism. Samples do not have synth oscillators; their recorded tone is the source.
- **Performance:** Start with low Sa and other carefully chosen raga-compatible support tones; avoid independent busy bass movement. Keep low-frequency layers from masking the tonic.
- **Audio effects:** First Utility: set Gain so a strong passage peaks roughly −18 to −12 dBFS before EQ (adjust by meter, no universal input Gain). EQ Eight: Band 1 low cut 40 Hz, 12 dB/oct, Q ~0.71; Band 2 bell 210 Hz, -2 dB, Q 1.10; other bands off. Bypass the cut if it removes needed body. Compressor: Threshold -19 dB, Ratio 3:1, Attack 20 ms, Release 130 ms, Dry/Wet 100%, Makeup off, output/makeup 0 dB initially; adjust threshold to about 2–4 dB gain reduction on louder passages, or bypass for an already stable/natural sound. Final Utility Gain 0 dB, Width 100%; level-match to bypass and keep the better sound.
- **Optional MIDI Pitch:** Insert Pitch before Velocity; start at 0 st. Audition −12 st only if moving the full phrase down one octave makes musical sense (check sample register and the fundamental with Tuner), then restore 0 st if bass becomes muddy. Never introduce non-raga scale notes.
- **Mixer starting position:** track fader -16 dB; Pan 0 (center); Send A −∞ (off); Send B −∞ (off) (post-fader). Solo to set input, then listen with the full arrangement; pan and fader values are starting offsets, not peak targets.

#### Mridangam

**Source / device order:** Drum Rack — separate low/open and high/closed hits in Simpler One-Shot. `Velocity → Drum Rack → Utility → EQ Eight → Compressor (only if needed) → Utility`.
- **MIDI effect:** Drag **Velocity** before the instrument. Set Out Low 58, Out Hi 110, Random 4 (set Random 0 when exact accents matter); default input range. Draw most notes in the middle of the range, accent deliberately. Set instrument velocity-to-volume response (Vel > Vol in Drift or Simpler if exposed; for Drum Rack set each pad) to about 35% for melodic sounds, 60% for drums; audition quiet and loud hits. Use clip note lengths to preserve the written phrases. Do not quantize bends or add Scale/Chord to force the raga.
- **Instrument:** Drag Drum Rack, then drag distinct authorized hits to separate pads; edit each pad’s Simpler. For a basic exercise map low hit to MIDI 36 and high hit to MIDI 38 (choose pads by MIDI number, not by DAW octave label). For one-hit parts use just one pad. These are practice mappings, not standardized Indian drum stroke assignments.
- **Transient / tail:** On each Simpler One-Shot, trim Start/End to clean edges, Fade In 1–3 ms, Fade Out 30 ms for short drums or 150 ms for long bells/impacts if truncating; leave a natural tail when possible. One-Shot has fades rather than a full classic ADSR. For a shaped alternative, choose Classic, Loop off and set Attack 2 ms; Decay 220 ms; Sustain 10% (~-20.0 dB if level is shown in dB); Release 100 ms. No synthesized oscillators for this sampled source.
- **Rhythm:** Practice Adi (8 counts (4+2+2)): put low hits at the beginning of each written group and occasional high hits between; keep group accents distinct. Use the tala diagram above and your own stroke vocabulary; this is not a prescribed theka or Carnatic sollukattu.
- **Audio effects:** First Utility: set Gain so a strong passage peaks roughly −18 to −12 dBFS before EQ (adjust by meter, no universal input Gain). EQ Eight: Band 1 low cut 45 Hz, 12 dB/oct, Q ~0.71; Band 2 bell 320 Hz, -2 dB, Q 1.20; other bands off. Bypass the cut if it removes needed body. Compressor: Threshold -18 dB, Ratio 2.5:1, Attack 20 ms, Release 95 ms, Dry/Wet 100%, Makeup off, output/makeup 0 dB initially; adjust threshold to about 1–3 dB gain reduction on louder passages, or bypass for an already stable/natural sound. Final Utility Gain 0 dB, Width 100%; level-match to bypass and keep the better sound.
- **Mixer starting position:** track fader -16 dB; Pan 0 (center); Send A -25 dB; Send B −∞ (off) (post-fader). Solo to set input, then listen with the full arrangement; pan and fader values are starting offsets, not peak targets.

#### Timpani

**Source / device order:** Simpler One-Shot — isolated timpani/impact hit (Trigger). `Velocity → Simpler → Utility → EQ Eight → Compressor (only if needed) → Utility`.
- **MIDI effect:** Drag **Velocity** before the instrument. Set Out Low 62, Out Hi 105, Random 3 (set Random 0 when exact accents matter); default input range. Draw most notes in the middle of the range, accent deliberately. Set instrument velocity-to-volume response (Vel > Vol in Drift or Simpler if exposed; for Drum Rack set each pad) to about 35% for melodic sounds, 60% for drums; audition quiet and loud hits. Use clip note lengths to preserve the written phrases. Do not quantize bends or add Scale/Chord to force the raga.
- **Instrument:** Drop an isolated authorized hit into Simpler; set One-Shot, Trigger; play its original pitch (MIDI 60 by default), tune pitched hits if required.
- **Transient / tail:** On each Simpler One-Shot, trim Start/End to clean edges, Fade In 1–3 ms, Fade Out 30 ms for short drums or 150 ms for long bells/impacts if truncating; leave a natural tail when possible. One-Shot has fades rather than a full classic ADSR. For a shaped alternative, choose Classic, Loop off and set Attack 2 ms; Decay 850 ms; Sustain 20% (~-14.0 dB if level is shown in dB); Release 450 ms. No synthesized oscillators for this sampled source.
- **Performance:** Trigger only at marked accents; let reverberation decay across the boundaries. Do not duplicate the sample on every beat.
- **Audio effects:** First Utility: set Gain so a strong passage peaks roughly −18 to −12 dBFS before EQ (adjust by meter, no universal input Gain). EQ Eight: Band 1 low cut 40 Hz, 12 dB/oct, Q ~0.71; Band 2 bell 220 Hz, -2 dB, Q 1.20; other bands off. Bypass the cut if it removes needed body. Compressor: Threshold -18 dB, Ratio 2.5:1, Attack 25 ms, Release 150 ms, Dry/Wet 100%, Makeup off, output/makeup 0 dB initially; adjust threshold to about 1–3 dB gain reduction on louder passages, or bypass for an already stable/natural sound. Final Utility Gain 0 dB, Width 100%; level-match to bypass and keep the better sound.
- **Mixer starting position:** track fader -18 dB; Pan 0 (center); Send A -23 dB; Send B −∞ (off) (post-fader). Solo to set input, then listen with the full arrangement; pan and fader values are starting offsets, not peak targets.

### Appendix B — Additional return-effect settings

Create or rename two Return Tracks (Create → Insert Return Track). Place devices directly on the returns, not on every instrument. Route both to the Master/Main at 0 dB, use post-fader sends, and keep all return-to-return sends off to avoid feedback. Begin with each track's Send A/B at the suggested level below (or off); the Dry/Wet on each return must be 100% so the source stays dry on its own track.

| Return | Devices and exact starting points |
|---|---|
| A — Room / space | Reverb: Dry/Wet 100%, Decay Time 2.50 s, Predelay 24 ms, leave Size at its factory default; Freeze off; EQ Eight after Reverb: low cut 180 Hz 12 dB/oct, high cut 7500 Hz 12 dB/oct; return fader 0 dB. |
| B — Phrase delay | Delay: Sync on for L/R, click 2 sixteenth-note units on both channels (eighth note ≈ 416.7 ms at 72 quarter-note BPM), Feedback 19%, Dry/Wet 100%, Ping Pong off initially, modulation off; EQ Eight after Delay: low cut 220 Hz, high cut 5200 Hz, 12 dB/oct on each; return fader 0 dB. |

Use delay only where an echo leaves space before the response; otherwise turn Send B off. For a free-time cue, set Delay time manually near 416.7 ms or leave it off; the grid is merely a sketch. For strict classical study favor natural room and dry direct sound. If the vocal becomes distant, lower A/B sends before boosting treble.

### Appendix C — Optional advanced master-bus work

1. Disable any default mastering chain while building the mix. Add Utility last on the Master/Main as a meter-level trim (Gain 0 dB, Width 100%). Adjust all relevant instrument group/track levels together if summed peaks approach clipping or the mix is unnecessarily quiet; leave several dB of headroom (−6 to −3 dBFS is a useful loudest-passage example, not a required level), without forcing every section to the same volume. Keep low-end centered; check mono temporarily with Utility Width 0%, then restore 100%.
2. Optional light bus Compressor: Ratio 1.5:1, Attack 30 ms, Release 150 ms, threshold start −12 dB and adjust for 0–1.5 dB gain reduction at the peak; Makeup off and level-match. Bypass if natural drums, vocals or strings lose their dynamics. Do not stack heavy compression on every track and the bus.
3. For a separate listening/master copy only, add Limiter last if available: Ceiling −1.0 dB (True Peak on if the version provides it), input Gain 0 dB initially, raise only if needed for peaks, aim for no more than 1–2 dB GR. A sample-peak ceiling is not a verified true-peak reading. No loudness normalization target is guaranteed; use a loudness/true-peak meter on the actual export if publishing. Keep an un-limited mix version.
4. Save, then export WAV 24-bit at project sample rate (e.g. 48 kHz for video); Normalize off, render Main/Master, include at least 4 seconds of silence at the end for the longest natural tails (extend if needed). Check for clicks, over-compression, clipping and effect tails after export. Re-open the Live Set and keep the original arrangement and dry sources.
<!-- production-lab:end -->

### Appendix D — Raga and tala visuals

**Mohanam — suggested pitch palette**

![Mohanam reference](../../Common/Images/Ragas/mohanam.svg)

**Adi tala — simplified 8-beat DAW cycle**

![Adi tala reference](../../Common/Images/Talas/adi.svg)

These illustrations teach pitch and grid alignment; raga practice also involves characteristic phrases and gamakas, and traditional Adi tala is more than a Western bar grouping.

### Other songs

- [Song 02](README_Song_02.md) · [Song 03](README_Song_03.md) · [Song 04](README_Song_04.md) · [Song 05](README_Song_05.md)
