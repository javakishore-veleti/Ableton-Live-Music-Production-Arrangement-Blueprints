# Ableton Live device, sound-design and mixing lab

Use this reusable reference with the **250 Indian song studies**. The per-song pages specify exact starting values for every planned track; this guide teaches where and why to change them. This is a Live 12-oriented teaching template, not a set of rendered presets or measured final mixes. Not every track needs every device. The objective is to support the emotion and meaning of the music; raga and tala guide the performance, not an automatic chord generator.

[Back to the handbook](../README.md) · [Indian song collection](../indian/README.md) · [Raga and tala diagrams](README.md)

## 1. Device order: know where you are working

![MIDI and audio signal flow](Images/Production/signal-flow.svg)

1. Select a track in Arrangement View, then Shift+Tab if Clip View is showing. Find a device in the Browser search field and drag it into Device View at the bottom. Devices process from left to right. Toggle the device activator to compare with bypass at matched loudness.
2. A MIDI effect modifies incoming *note data*. The instrument converts the note data into audio. After the instrument, audio effects modify that audio. On a recorded Audio track there are no MIDI notes unless you deliberately create a separate MIDI part.
3. A sample-based instrument (Simpler or a Drum Rack pad) plays back an isolated instrument recording. A synth (Drift, Analog, Operator or Wavetable) generates or shapes a waveform internally. Neither a real vocal recording nor a real acoustic instrument track has DAW oscillators. Choose the correct source for the music, then process it carefully.
4. The Mixer follows track devices: track Volume (dB), Pan (L/R), and post-fader Send A/B (dB). Return effects should be fully wet. The sum of all tracks and returns reaches Main/Master; digital clipping there cannot be cured by turning down your speakers.

## 2. Device availability and substitutes

The song recipes prioritize **Simpler, Drum Rack, Drift, Velocity, EQ Eight, Compressor, Utility, Reverb and Delay**. Browser contents depend on Live version, edition and installed Packs. Device labels can differ. The recipes do not assume a named Indian instrument sample is shipped with Live. Make your own isolated, dry instrument recording, use a legitimately available licensed sample/preset, or record a musician. A synth or pitched sample can be a sketch, but is not an authentic replacement for the playing technique and articulations of veena, tabla, mridangam, bansuri, etc.

| Recommended device | If missing or unavailable |
|---|---|
| Simpler / Drum Rack | Use an installed sampler or load/arrange individual authorized hits on an Audio track; use clip gain and fades. |
| Drift | Live 11.3+ or later where included; use another available subtractive synthesizer and match waveform and ADSR by ear. If no synth is available, use Simpler with a licensed isolated waveform/sample. Operator and Wavetable are optional, edition-dependent choices; they are not one-for-one replacements for Drift controls. |
| EQ Eight | If not included, use Channel EQ or EQ Three if available; use their low/mid/high bands and adjust by ear. A broad mid cut is not identical to an exact parametric frequency/Q. |
| Compressor | Use available native dynamics or intentionally skip and even the loudest clips by clip gain/automation. |
| Auto Filter, Saturator, Limiter | Optional. Use instrument filter or omit coloration/limiting; leave headroom. |
| Velocity, Pitch, Arpeggiator | If missing, edit note velocity, transpose the appropriate MIDI notes by octaves, or manually draw a rhythm. Never force a Western scale or arpeggio over raga-specific movement. |

## 3. Instrument envelopes (ADSR)

![ADSR envelope and time/level axes](Images/Production/adsr.svg)

- **Attack**: time to reach the maximum after note-on; longer attacks soften transients.
- **Decay**: time from peak to sustain level. Shorter is more pluck-like.
- **Sustain**: held level, not time. Some instruments display percent; Simpler Classic may display dB. For a linear amplitude comparison, 50% is about −6.0 dB; 25% about −12.0 dB. Envelope curves and implementations differ, so match by ear.
- **Release**: time to fade after note-off. A pad may overlap several notes; a fast drum should not blur neighboring strokes.

In Simpler load a legally sourced single pitched note → choose Classic → open Controls → look for the amplitude envelope. Tune the sample using Tuner and Transp/Detune. Adjust the A/D/S/R of that sample. Sustain only lasts if the sample has sufficient duration or has a suitable loop. One-Shot Trigger is for isolated hits; its Fade In/Out controls replace the amp ADSR. In Drum Rack select the pad, then configure the Simpler for that pad. To learn, audition the same two notes with 5 ms vs 100 ms Attack and 100 ms vs 500 ms Release. Listen for a real transient or an unwanted overlap.

In Drift select **Envelope 1** (amplitude) rather than Envelope 2 (modulation). Change Attack, Decay, Sustain and Release on Env 1. If the sound does not change, check that the selected envelope is amplitude and the note is held long enough.

## 4. Oscillators and filter design

Drift is a native subtractive synth with two oscillators, their mixer, noise, low-pass/high-pass filtering, and envelopes. For an airy original pad, start with Osc 1 Triangle, octave 0, mixer −12 dB; Osc 2 Saw, octave 0, mixer −19 dB, Detune 0 st, Noise off. Activate filter routing for both oscillators and use Type I low-pass Freq 2.4 kHz, Res 10%. Env 1: A 440 ms, D 780 ms, S 72%, R 1100 ms; Poly 6 voices. Set other modulation amounts to zero for the first comparison. A sine is comparatively smooth; triangle has mild harmonics; saw is brighter; rectangle can sound more hollow. Audition oscillator 2 alone and then with oscillator 1. Keep the same final listening level.

**Optional customization:** set Osc 2 detune by a few cents if supported, then restore 0 if the tonic beats unpleasantly. Lower cutoff to 1.2 kHz and raise to 4.0 kHz to hear the difference. A higher cutoff passes more high-frequency information; higher resonance emphasizes the cutoff region. On a pulsing synth bass use Mono, a lower cutoff, and faster amplitude envelope. Pitch bend or microtonal ornaments should follow the intended raga; the plug-in's Western semitone grid is only a starting point. Use the song's exact oscillator settings instead of the example when a Drift track is planned.

## 5. Gain, frequency and dynamics: the actual workflow

| Parameter | What to enter / observe | Why |
|---|---|---|
| Frequency | 1 kHz = 1000 Hz; 4.99 kHz is suitable when 5.00 kHz is requested | A tiny rounding difference rarely matters. Do not spend time fighting the mouse. |
| First Utility Gain / clip gain | Play the strongest clip; aim for peaks around −18 to −12 dBFS on a meter before dynamics | Consistent starting signal, not a target fader number. If you cannot see a pre-effect meter, solo and bypass following devices temporarily with track fader at 0 dB. |
| EQ Eight low cut | Band 1, choose 12 dB/oct low-cut shape and enter the frequency in Hz; Q near 0.71 if controllable | Remove only unwanted low rumble; sweep gently and stop if the body disappears. |
| EQ Eight bell | Band 2, choose bell, enter frequency, gain (negative dB for cut), Q | Narrower/Q higher affects less of the spectrum; a static cut may not be needed for every sample. |
| Compressor threshold | Enter the suggested dB, then lower/raise until the gain reduction (GR) indicator shows the desired amount on louder passages | A threshold only works relative to the input level. If no compression is needed, bypass it. |
| Ratio | 2:1 for a gentle start; 3:1 for some uneven voices | Slope for signal above threshold. At 2:1, 6 dB above threshold becomes about 3 dB above threshold at steady state. |
| Attack / release | e.g. 20 ms / 120 ms; adjust against the actual transients | Attack too short can dull a drum; too long can let peaks through. Release too short can pump/distort; too long can flatten phrasing. |
| Makeup / output | Makeup auto off; start Out at 0 dB, then level-match | Louder is not necessarily better. |
| Utility Width | 100% unchanged; 0% mono test; restore afterwards | Check low-end and mono compatibility, not artificial widening. |
| Mixer Volume / pan | Enter the page's dB fader; center by double-click where supported, move toward 15L or 15R as desired | Volume is a relative gain change; pan changes stereo placement. |
| Sends | −∞ is off; e.g. −24 dB sends a little signal to a return | Controls source-to-return amount. Keep returns 100% wet and no return-to-return feedback. |

A compressor is not a required effect on every track. For naturally stable drone, pad or sampled percussion, the best setting may be bypassed. Set values and audition. On vocals use clean recordings first, edit uneven phrases via clip gain, and then apply gentle compression if needed. Do not strip away gamakas, vibrato or the natural dynamics of a tala.

## 6. Musical MIDI effects

- **Velocity**: put before the instrument; adjust Out Low/Out Hi, Random 0 for exact accents or a small value for gentle variation. To hear the effect, make sure the instrument responds to velocity. Set one louder and one softer note in the piano roll and compare. Avoid compressing all note velocities into the same number.
- **Pitch**: a 0 st default is neutral; −12/+12 st shifts by an octave. Audition on a drone or bass only if register needs changing and check tonic. Do not randomly transpose raga notes.
- **Scale / Chord**: not automatically required. Scale mapping changes pitch classes; it cannot enforce the ascent/descent, gamaka or grammar of Kalyani (or any other raga). Chord generation may add pitches or create unsuitable harmony. Keep them off unless the musical choices are intentional.
- **Arpeggiator**: optional for electronic/fusion parts, start Up, 1/8, 65% Gate, Steps 0, Hold off. Feed only pitches you selected; avoid indiscriminate arpeggiation of devotional/classical vocal or percussion parts.
- **Note Length** (optional exercise): on a deliberately repeated synth pulse only, compare a held note vs a set 1/8 duration in Sync mode if available. Do not use it on detail-rich melodic phrases or live articulation. For percussion One-Shot Trigger, note duration does not stop playback.

## 7. Other audio effects and automation

- **Reverb:** on Return A set Dry/Wet 100%, Predelay and Decay according to the song. Add an EQ after the reverb to prevent low rumble and high-frequency wash. Leave Freeze off. Longer tails suggest larger spaces but can hide syllables and strokes. Adjust sends individually.
- **Delay:** on Return B set Dry/Wet 100%. Live's synced numbered buttons are sixteenths: 2 = 1/8, 4 = 1/4. Use Feedback under about 20% for this learning exercise. Disable return-to-return sends. In time mode at 90 BPM, eighth note is 333.3 ms; calculate 30,000/BPM. Use feedback only if repetitions stay out of the next phrase.
- **Auto Filter:** as an optional clean filter on a synth/pad, low-pass 12 dB/oct, cutoff 4.2 kHz, low resonance, modulation off. Automate cutoff over a transition; if a sound loses body, undo the move.
- **Saturator:** optional for electronic bass/texture, Analog Clip curve, Drive +1 dB, Output −1 dB, Dry/Wet 25%. Level-match and bypass if it adds grit you do not want. Avoid forcing distortion on sacred vocal/percussion sounds.
- **Limiter:** only on a separate listening-master version. Ceiling −1 dB, gain 0 dB initially; GR 0–2 dB on transients. True Peak option if available; check the real output with a meter. Do not derive streaming loudness or a final mastering result from these template settings.

To automate, select Arrangement View → show Automation Mode (`A`, if computer MIDI keyboard input is off), choose Mixer → Track Volume or the specific device parameter, then insert breakpoints around the time selection. Return to the baseline after each experiment. Automation is not the same as permanently changing the whole track. Listen in context and save a version before experiments.

## 8. Repeatable beginner listening checklist

- [ ] Source is tuned to Sa, note timing and tala cycle make sense; the planned instruments only play in their active bars.
- [ ] No track input or Main/Master clips; every EQ and Compressor improves the sound at matched loudness.
- [ ] Lead words/phrases still audible against drone, rhythm and replies; no unnecessary doubling.
- [ ] Effect tails resolve naturally, stereo balance still works in mono; Width restored to 100%.
- [ ] Export un-limited mix with headroom and optional separate limited listening copy; Normalize off, 24-bit WAV. Compare the actual export to the Live Set.

## Official Ableton references

- [Live 12 instrument reference](https://www.ableton.com/en/live-manual/12/live-instrument-reference/)
- [Live 12 MIDI effect reference](https://www.ableton.com/en/live-manual/12/live-midi-effect-reference/)
- [Live 12 audio effect reference](https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/)
- [Compare Live editions](https://www.ableton.com/en/live/compare-editions)

The manuals describe actual device controls; all numeric practice values in this repository are original starting recipes, not settings prescribed by Ableton.
