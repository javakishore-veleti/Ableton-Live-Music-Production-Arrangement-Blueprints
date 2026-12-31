# Acid House — Drum Pattern Library (Ableton Live)

A hands-on, reproducible Acid House drum programming study with **five MIDI clips**, a personally designed four-bar turnaround, and practical instrument, gain, velocity and effects settings. The diagrams in this folder are original step-sequencer visualizations of the implemented MIDI arrangements.

## Visual overview

![Acid House main groove, customized fourth-bar fill, and four variations](Images/Acid_House_Overview.svg)

The overview above summarizes all five clips with colored kick, snare and hi-hat triggers. The fourth bar includes the intentional two-kick turnaround.

## Session setup

| Setting | Value |
|---|---|
| Tempo | 120 BPM |
| Meter | 4/4 |
| MIDI grid | 1/16 |
| Track 1 | Drum Rack (MIDI) |
| Main clip 001 | 4 bars |
| Variation clips 002–005 | 1 bar each |
| Groove | None (straight sixteenths) |
| Drum Rack track gain | Approximately -5.5 dB in the last screenshots |
| Audio effects | Dry signal path; no additional Drum Rack chain effects in the final view |

The patterns are **MIDI drum triggers**, not pitched melody notes. Each bar has 16 steps. The MIDI coordinate uses **bar.beat.sixteenth**, for example `1.4.3` is the third sixteenth step of beat four.

## Drum Rack mapping

| MIDI note | Pad / device | Role | Production note |
|---|---|---|---|
| C1 | Acid Kick — Ableton Drift | Kick | Four-on-the-floor foundation, plus optional fills |
| C#1 | Speedy Snares | Snare | Backbeat and selected extra hits |
| D1 | Hihat Closed 909 — sample in Simpler | Closed hi-hat | Offbeat groove and variation fills |

> Device identification is based on the Ableton screenshots. Patch parameters for the snare were not visible, so they are not fabricated here.

## Completed drum pattern library

The steps below use **1–16** within each bar. The recommended starting note length is **1/16**; short sample playback can be controlled in its instrument.

| Clip | Length | Kick steps | Snare steps | Closed hi-hat steps |
|---|---|---|---|---|
| 001 — Acid House Main Pattern | 4 bars | 1, 5, 9, 13 (base bar) | 5, 13 | 3, 7, 11, 15 |
| 002 — Acid House Variation | 1 bar | 1, 5, 9, 13, 16 | 5, 13, 16 | 3, 7, 11, 12, 15 |
| 003 — Acid House Variation | 1 bar | 1, 5, 7, 9, 13 | 5, 13, 14, 16 | 3, 7, 8, 11, 15 |
| 004 — Acid House Variation | 1 bar | 1, 5, 9, 13 | 5, 13, 15, 16 | 3, 4, 7, 8, 11, 12, 15, 16 |
| 005 — Acid House Variation | 1 bar | 1, 5, 9, 13, 15 | 5, 10, 13 | 3, 4, 7, 9, 11, 12, 15 |

**Clip 001 custom ending:** In **bar four**, keep the regular kicks at steps 1, 5, 9 and 13, then add kicks at **steps 15 and 16** (`4.4.3`, `4.4.4`). This deliberate fill leads back into the next loop, rather than an error that needs removing.

**Verification note:** Clips 003–005 were visually reviewed against the screenshots, and clip 002 was edited in Session View. The exact final position of the last kick in clip 002 should be rechecked in Ableton when reproducing this documented target.

### Clip 001 — Main four-bar groove

![001 base one-bar groove](Images/Pattern_001.svg)

Repeat the base groove for bars 1–3. Bar 4 uses the custom turnaround:

![001 custom fourth-bar kick turnaround](Images/Pattern_001_Custom_Bar4.svg)

### Clip 002 — Variation

![002 variation](Images/Pattern_002.svg)

### Clip 003 — Variation

![003 variation](Images/Pattern_003.svg)

### Clip 004 — Variation

![004 variation](Images/Pattern_004.svg)

### Clip 005 — Variation

![005 variation](Images/Pattern_005.svg)

## Velocity programming

![Recommended MIDI velocity levels](Images/MIDI_Velocities.svg)

These values are **creative starting points**, not obligatory values; the Ableton screenshots include deliberate note-to-note variation.

| Part | Suggested MIDI velocity | Adjustment |
|---|---:|---|
| Main kick | 110 | Typically 105–115 |
| Snare | 100 | Typically 95–105 |
| Closed hi-hat | 75 | Vary around 65–85 for accents |
| Extra kick at 4.4.3 | 85 | Softer anticipation hit |
| Extra kick at 4.4.4 | 100 | Stronger lead-in to bar one |

For an alternating offbeat hi-hat feel, experiment with **85 / 65 / 80 / 70** across four main hi-hat notes. To edit manually in Live, select individual notes in the MIDI editor and change their velocities in the velocity lane. The **Velocity** MIDI parameter and a device's **Volume** are different controls.

## Volume and sample settings

| Device / control | Observed or suggested value | Notes |
|---|---|---|
| Drum Rack track fader | Approximately **-5.5 dB** (observed) | Screenshot value; adjust by ear during gain staging |
| Hihat Closed 909 / Simpler volume | **-12 dB** (observed) | Instrument gain, separate from MIDI velocity |
| Hi-hat Simpler playback | **1-Shot / Trigger** (observed) | Plays a one-shot sample |
| Hi-hat Simpler Gain | **0 dB** (observed) | Sample gain |
| Hi-hat Simpler Fade In | **0 ms** (observed) | Preserves crisp onset |
| Hi-hat Simpler Fade Out | **0.10 ms** (observed) | Minimal tail fade |
| Hi-hat Transpose | **0 semitones** (observed) | Unpitched by default |
| Hi-hat Vol to Vel | **45%** (observed) | Velocity affects playback loudness |
| Master output | Watch peaks, avoid clipping | Do not aim for a fixed final loudness while programming |

**Note:** MIDI note velocities do not map directly to dB. Instruments may respond differently depending on velocity sensitivity.

## Instrument sound design — Acid Kick

![Acid Kick ADSR visualization](Images/Acid_Kick_ADSR.svg)

Observed in the Drift synth:

| Parameter | Value | Meaning |
|---|---|---|
| Attack | 0 ms | Immediate transient |
| Decay | 464 ms | Falling amplitude body |
| Sustain | -∞ dB | No sustained note level |
| Release | 122 ms | Tail after MIDI note-off |
| Playback | Mono | Avoid overlapping held synth voices |
| Drive | 18% | Adds harmonic coloration |

These are **observed patch settings**, not universally recommended settings for every kick. Listen critically when the final two kicks land close together.

## Effects and signal path

![Drum Rack instrument and effects signal flow](Images/Effects_Signal_Flow.svg)

The latest screenshots show the kick synth, snare, and 909 hi-hat in the same Drum Rack with a **dry** effect chain. The earlier Hybrid Reverb device was removed. Start by checking the raw rhythm before adding effects.

Optional **later** processing, not shown as completed:

| Effect | Suggested initial approach | Why |
|---|---|---|
| EQ Eight | Only subtract unwanted mud or harshness if audible | Make drums clearer without losing character |
| Drum Buss / mild saturation | Increase carefully, level-match against bypass | Additional punch and harmonics |
| Compressor | Use only if dynamics need controlling | Avoid flattening the kick |
| Short room reverb (snare send) | Low send, short decay | Space without washing out the groove |
| Utility | Gain staging and mono checks | Keep low frequencies controlled |

Avoid heavy, long hall reverb on the closed hi-hat in the initial pattern. Do not claim these optional effects have been applied until the actual Ableton session is updated.

## Beginner reproduction workflow

1. Set Live to **120 BPM**, **4/4**, and the MIDI editor grid to **1/16**.
2. Create a **MIDI** track and load a **Drum Rack**; place the kick, snare and 909 closed hi-hat on C1, C#1 and D1.
3. Create a **four-bar MIDI clip** and enter the clip 001 main groove in every bar; in bar four add the two additional kicks at `4.4.3` and `4.4.4`.
4. Duplicate the clip as a **new Session View clip**, rename to clip 002, and set its loop length to **one bar**. Edit its notes to the 002 table above.
5. Duplicate clip 002 to make clip 003, and repeat for 004 and 005. **Cmd+D** on a clip creates a duplicate clip, not a new track.
6. Listen to clips one at a time. Compare the energy of each variation and the main loop's bar-four turnaround.
7. Adjust individual velocity markers. Keep the strong kick pulse stable; use lower velocity on selected hi-hats and fills.
8. Confirm the hi-hat is using the **909 sample in Simpler**, not the earlier synthesizer preset.
9. Leave reverb and processing off initially. Check levels, save the Ableton Set, and only then add tasteful effects or begin arranging a full track.

## File index

- [Images/Acid_House_Overview.svg](Images/Acid_House_Overview.svg) — complete pattern reference image
- [Images/Pattern_001.svg](Images/Pattern_001.svg) — base groove
- [Images/Pattern_001_Custom_Bar4.svg](Images/Pattern_001_Custom_Bar4.svg) — personal turnaround
- [Images/Pattern_002.svg](Images/Pattern_002.svg) — variation 002
- [Images/Pattern_003.svg](Images/Pattern_003.svg) — variation 003
- [Images/Pattern_004.svg](Images/Pattern_004.svg) — variation 004
- [Images/Pattern_005.svg](Images/Pattern_005.svg) — variation 005
- [Images/MIDI_Velocities.svg](Images/MIDI_Velocities.svg) — velocity overview
- [Images/Acid_Kick_ADSR.svg](Images/Acid_Kick_ADSR.svg) — sound-design envelope
- [Images/Effects_Signal_Flow.svg](Images/Effects_Signal_Flow.svg) — signal flow and optional processing guidance
