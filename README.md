<div align="center">

# Drone Keys

**A MIDI performance keyboard for Mozaic on iPhone and iPad**

[**Download v1.2**](https://github.com/Marcos-A/drone-keys/releases/download/v1.2.0/DroneKeys-v1.2.txt) · [Quick start](#quick-start) · [MIDI routing](#midi-routing) · [Hardware](#hardware-monitor) · [Changelog](CHANGELOG.md)

</div>

Latch a low C on one synth, add a chord on another and play a melody over both. The first two layers keep sounding while you reach for the filter, ride the feedback or reshape the reverb.

Drone Keys is a programmable keyboard and note latch for Bram Bos’s Mozaic. Play from the touchscreen, a MIDI keyboard or both. It sends MIDI to your instruments, which produce the audio. You decide when each note starts and stops, with no sequence to program.

Built for drone, dark ambient and experimental performance, it works equally well for slow soundscapes, industrial textures, noise and power electronics.

<!-- Add a screenshot of the main keyboard in AUM here when available. -->

## Quick start

1. Install [Mozaic Plugin Workshop](https://apps.apple.com/us/app/mozaic-plugin-workshop/id1457962653).
2. Download [DroneKeys-v1.2.txt](https://github.com/Marcos-A/drone-keys/releases/download/v1.2.0/DroneKeys-v1.2.txt) or open the [script on GitHub](DroneKeys-v1.2.txt). Copy the entire file.
3. Replace the contents of Mozaic’s **CODE** editor with the script and press **UPLOAD**. Save it as a Mozaic preset.
4. In AUM or another compatible AUv3 MIDI host, load Mozaic on a MIDI channel and open the preset. Load a synth on an audio channel.
5. Connect Mozaic’s MIDI output to the synth and let it receive on channel **1**.

Standalone Mozaic is useful for editing and saving presets. Use an AUv3 MIDI host for external MIDI routing.

**Play your first drone.** Start in **HOLD** on target 1. Tap **C2**, then **OCT +** and **G3**. Both notes should sustain. Tap **G3** again to leave the low C playing. Tap **ALL OFF** to release it.

## Playing live

Each of the 16 possible targets has its own MIDI channel, held notes and playing mode. The pads show the selected target’s notes in green; a note sounding on another target takes another colour and names that target, for example **C3 T2**. Switching targets or octaves leaves existing layers intact. In **PLAY**, releasing a key sends Note Off to the instrument where you started the note, even after switching targets.

| On the main keyboard | What happens |
| --- | --- |
| **12 chromatic pads** | Play one octave. Use **OCT −** and **OCT +** to move between registers. |
| **HOLD** | Tap a note once to latch it and again to release it. |
| **PLAY** | Hold a note for as long as you want it to sound. If touch and hardware share a note, release both to end it. |
| **ALL OFF** | Release the selected target across every octave. |
| **SHIFT → PANIC ALL** | Release all targets and reset sustain on every configured channel. |

> [!IMPORTANT]
> Switching **HOLD / PLAY** releases the selected target’s notes. A HOLD or PLAY control on a target already in that mode changes nothing. Stopping the host transport releases all active notes. Saved sessions restore settings without restarting drones. Long effect tails can continue after release.

### Four screens

| Screen | How to get there | What you can do |
| --- | --- | --- |
| Performance | Open the preset or press **SHIFT** from another screen | Play, change octave and switch targets. |
| Settings | **SHIFT** from performance | Set **In Ch**, **Fix V** and **Tgts**. Choose hardware, velocity, octave and first-pad modes. |
| Hardware monitor | **SHIFT → HW MONITOR** | Inspect incoming keys without triggering notes from the display. |
| CC setup | **SHIFT → CC SETUP** | Monitor control changes and assign hardware controls, on three pages of actions. |

**BACK** returns one level. The four screens use Mozaic’s built-in pad and knob layout.

### Main knobs

| Knob | Function | Initial setting |
| --- | --- | --- |
| **T Oct / F Oct** | Touch octave, independent or following input | C2, independent |
| **Fix V** | Velocity for touch and optional hardware override, 1–127 | 100 |
| **Target** | Output channel, from 1 through the configured target count | 1 of 4 |
| **HOLD / PLAY** | Mode for the current target | HOLD |

The main page shows six notes a row, then **OCT −** and **OCT +** at the end of the top row and **HOLD/PLAY** and **ALL OFF** at the end of the bottom row. **PADS FROM C** (the default) starts at C; **PADS FROM F** starts at F, as the FM-1’s keys do.

```text
PADS FROM C   C   C#  D   D#  E   F    OCT-  OCT+
              F#  G   G#  A   A#  B    HOLD  ALL OFF

PADS FROM F   F   F#  G   G#  A   A#   OCT-  OCT+
              B   C   C#  D   D#  E    HOLD  ALL OFF
```

In settings, **INDEP OCT** keeps the touchscreen in your chosen register. **FOLLOW OCT** moves it to the octave of the incoming note when **HW IN** is on. Playing B3 then C4 can shift the display. External pitches stay unchanged.

MIDI notes alone cannot reveal a keyboard’s exact transposition setting. Pressing its octave button may send nothing until you play the next note.

## MIDI routing

### One instrument

```text
Drone Keys ──MIDI──► Synthesizer ──► Audio effects
```

Leave **Target** at 1. Add effects after the synth so you can shape the sound while the notes sustain.

### Independent keyboards

```text
Drone Keys 1 ──► Synthesizer 1
Drone Keys 2 ──► Synthesizer 2
Drone Keys 3 ──► Synthesizer 3
```

Load one Mozaic instance per instrument. Route each instance only to its own synth. All three can use target 1.

### One keyboard for several instruments

```text
                ┌── MIDI Ch 1 ──► Bass
Drone Keys ─────┼── MIDI Ch 2 ──► Pad
                └── MIDI Ch 3 ──► Lead
```

1. In AUM, open the **MIDI Matrix** and connect the same Mozaic output to all three synth destinations.
2. Tap each destination name to open its MIDI filter. Enable only channel **1** for Bass, **2** for Pad and **3** for Lead.
3. In Drone Keys, tap **SHIFT**, set **Tgts** to **3** and tap **BACK**.
4. Latch a bass note on T1 and a chord on T2. Select T3 and switch it to **PLAY** for the lead. **ALL OFF** on T2 removes just the chord.

### External keyboard

```text
MIDI keyboard ──► Drone Keys ──► Virtual instruments
```

Route the keyboard to Mozaic. Remove direct routes from the keyboard to the synths to avoid doubling. Leave the keyboard transmitting on channel **1**, set **In Ch** to **1** and enable **HW IN**. The **Target** knob chooses the outgoing channel.

**HW VEL** passes incoming velocity through. **FIXED VEL** uses **Fix V** instead. Turn **HW IN** off to monitor keys without triggering notes. Touch remains available and latched drones continue.

## Hardware monitor

The main header separates what your hands are doing from what the instruments are playing.

```text
T1 | Active 2/5 | HW B3 IN 100 OUT 40 PRESSED
```

| Readout | Meaning |
| --- | --- |
| **T1** | Target 1 is selected. |
| **Active 2/5** | Two notes are active on T1 and five across all targets. |
| **HW B3** | B3 was the last incoming note on the configured input channel. |
| **IN 100** | The keyboard sent velocity 100. |
| **OUT 40** | Drone Keys sent a new Note On at velocity 40 for that event. |
| **PRESSED / RELEASED** | The last key is physically down or up, regardless of latching. |

**OUT --** means the last incoming Note On produced no new Note On. This can happen when you toggle a held note off, share an already sounding pitch or disable hardware triggering. Changing **Fix V** later leaves the recorded value unchanged.

Open **SHIFT → HW MONITOR** for a read-only view of the last note’s octave, pitch, velocity and total number of keys down across octaves. Monitoring continues with **HW IN OFF**.

| Colour | Meaning |
| --- | --- |
| White / lavender | Natural notes and information / sharp notes |
| Yellow | A hardware key is down. On the main keyboard, illumination still shows whether the note is active. |
| Green | Active note on the selected target |
| Colour 6 with **T2**, **T3**… | Active note on another target, the lowest one holding it |
| Light blue | Performance and configuration controls |
| Red | Release and panic controls |
| Magenta | Last played note after release in the hardware monitor |

## MIDI CC Learn

Open **SHIFT → CC SETUP**. Enable **CC IN**, tap a Learn pad and move a control. Drone Keys remembers both the CC number and its MIDI channel. Assigning the same pair again moves it to the new action. Tap **CLR** under a mapping to remove it. **PAGE** steps through the three pages of actions.

| Page | Learn pad | Action |
| --- | --- | --- |
| 1 | **LEARN HOLD** | Put the selected target in HOLD. |
| 1 | **LEARN PLAY** | Put the selected target in PLAY. |
| 1 | **LEARN OFF** | Release the selected target. |
| 1 | **LEARN PANIC** | Release all targets. |
| 2 | **LEARN TARGET** | Select a target across the control’s 0–127 range. |
| 2 | **LEARN TGT +** | Select the next target, up to **Tgts**. |
| 2 | **LEARN TGT −** | Select the previous target, down to 1. |
| 2 | **LEARN MODE** | Switch the selected target between HOLD and PLAY. |
| 3 | **LEARN OCT +** | Raise the touch octave, up to 9. |
| 3 | **LEARN OCT −** | Lower the touch octave, down to −1. |

TARGET follows a fader or knob. Every other action is a button: it fires once each time the value crosses from below 64 to 64 or higher. With **FOLLOW OCT** on, the next hardware note moves the touch octave again, as it does after the **OCT** pads. **CC IN** works independently of **HW IN**. The monitor listens on all channels. **NO CC YET** means no control change has arrived since loading, even if notes work normally.

## FM-1 and RemoteFM1 in AUM

The project owner tested an M-VAVE FM-1 running **FMini-1 v2.6.0** over USB-C with Drone Keys in Mozaic and multiple RemoteFM1 instances in AUM on iPad. You can substitute other MIDI keyboards and synths.

To use the FM-1 solely as a controller and avoid double audio, open **PRESET SETTINGS** in FMini-1, set **VOLUME** to **0** and save a dedicated silent preset. Route its MIDI only to Mozaic. In AUM, choose **Settings → Mic & Speaker → Output Route**. The iPad’s built-in speakers worked with the FM-1 connected and resolved the perceptible latency heard over AirPlay.

This particular firmware and device sent velocity 100 consistently. No outgoing CC messages were observed from its knobs. Other firmware may behave differently.

### FM-1 knobs as CC controls

The official FMini-1 sends no CCs from the FM-1’s knobs. A fork, [Marcos-A/fmini-1](https://github.com/Marcos-A/fmini-1/tree/fm1-knob-cc-out), adds two settings in **GLO → MIDI SETTINGS**:

- **KNOB CC OUT**: OFF or a channel. KNOB 1–4 send CC 102–105.
- **KNOB CC MODE**: each knob **SMOOTH** (a 0–127 value) or **BUTTON** (one press per click: CC 102–105 turning right, CC 106–109 turning left).

A **BUTTON** knob gives two Drone Keys buttons, so each click fires its action once. For example:

| FM-1 knob (BUTTON) | Turn right | Turn left |
| --- | --- | --- |
| KNOB 1 | TGT + | TGT − |
| KNOB 2 | HOLD | PLAY |
| KNOB 3 | PANIC | OFF |
| KNOB 4 | OCT + | OCT − |

Choose **PADS FROM F** in settings so the touch pads start where the FM-1’s keys do. The FM-1’s keys start on F, so C is its 8th key; use its **OCT −** to reach the C below.

To learn one, tap the Learn pad and give the knob a single click in that direction. Keep **TARGET** on a **SMOOTH** knob if you prefer sweeping through targets.

## Testing and compatibility

| Evidence | Coverage |
| --- | --- |
| **Project owner’s iPad tests in AUM** | Touch and external notes together, HOLD and PLAY, multi-octave drones, independent and following octaves, per-target modes, switching targets with keys down, correct Note Off routing, selective release and global panic. |
| **Input and session tests in AUM** | Hardware monitoring, disabling note input, session save and restore, and transport stop. AUM’s built-in keyboard supplied variable velocities for testing input detection and fixed override. |
| **External simulation** | Randomized runs of 3,000 events plus targeted checks of note ownership, octaves, CC mappings and velocity reporting. The simulation exercised the logic outside Mozaic. |
| **CC Learn with an FM-1** | Version 1.1: MODE, OFF, TARGET and PANIC learned from the FM-1’s knobs over USB on the FMini-1 fork. |
| **Still to verify** | Version 1.2’s TGT +/−, OCT +/− and second CC page on an iPad, other hosts and a broader range of devices and firmware. |

## Resources and contributions

[Mozaic programming manual](https://ruismaker.com/manuals/mozaic.pdf) · [AUM routing guide](https://www.kymatica.com/aum/help) · [Version history](CHANGELOG.md)

[Report an issue](https://github.com/Marcos-A/drone-keys/issues) with your device, firmware, host, channel routing and steps to reproduce the problem. For stuck notes, include the target, playing mode and header readout.

**License** — No license has been specified. Please contact the maintainer before redistributing or adapting the script.
