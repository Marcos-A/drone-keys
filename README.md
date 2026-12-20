<div align="center">

# Drone Keys

**A MIDI performance keyboard for Mozaic on iPhone and iPad**

[**Download v1.2**](https://github.com/Marcos-A/drone-keys/releases/download/v1.2.0/DroneKeys-v1.2.txt) · [Quick start](#quick-start) · [Screens](#the-four-screens) · [Targets](#targets) · [CC Learn](#midi-cc-learn) · [FM-1](#using-an-m-vave-fm-1) · [Changelog](CHANGELOG.md)

</div>

Latch a low C on one synth, add a chord on another and play a melody over both. The first two layers keep sounding while you reach for the filter, ride the feedback or reshape the reverb.

Drone Keys is a keyboard and note latch for Bram Bos’s Mozaic. Play from the touchscreen, a MIDI keyboard or both. It sends MIDI to your instruments; they make the sound. You decide when each note starts and stops, with no sequence to program.

Built for drone, dark ambient and experimental performance: slow soundscapes, industrial textures, noise and power electronics.

<!-- Add a screenshot of the main keyboard in AUM here when available. -->

## Quick start

1. Install [Mozaic Plugin Workshop](https://apps.apple.com/us/app/mozaic-plugin-workshop/id1457962653).
2. Download [DroneKeys-v1.2.txt](https://github.com/Marcos-A/drone-keys/releases/download/v1.2.0/DroneKeys-v1.2.txt) (or open the [script on GitHub](DroneKeys-v1.2.txt)) and copy the whole file.
3. In Mozaic, paste it into the **CODE** editor, press **UPLOAD** and **SAVE** it as a preset.
4. In **AUM** (or another AUv3 MIDI host), load Mozaic on a MIDI channel and open the preset. Load a synth on an audio channel.
5. In AUM’s MIDI matrix, connect Mozaic’s output to the synth. Let the synth receive on channel **1**.

> [!NOTE]
> Use Mozaic inside a host such as AUM. The standalone Mozaic app is fine for editing and saving presets, but external MIDI (a keyboard, the FM-1’s knobs) does not reach it.

**Your first drone:** in **HOLD** on target 1, tap **C2**, then **OCT +** and **G3**. Both notes keep sounding. Tap **G3** again to stop it. Tap **ALL OFF** to stop the C.

## The four screens

| Screen | How to open it | What it is for |
| --- | --- | --- |
| **Main** | Opens with the preset; **SHIFT** returns to it | Play, change octave, switch targets |
| **Settings** | **SHIFT** from the main screen | Input, velocity, octave and pad options |
| **CC setup** | Settings → **CC SETUP** | Assign MIDI controls (CC Learn) |
| **Hardware monitor** | Settings → **HW MONITOR** | See incoming keys without playing them |

**BACK** goes up one level.

### Main screen

Twelve notes, six a row, with the controls at the end of each row:

```text
START C   C   C#  D   D#  E   F    OCT-  OCT+
          F#  G   G#  A   A#  B    HOLD  ALL OFF

START F   F   F#  G   G#  A   A#   OCT-  OCT+
          B   C   C#  D   D#  E    HOLD  ALL OFF
```

**START C** is the default. **START F** (in settings) starts at F, for keyboards whose lowest key is F, such as the FM-1: choosing it jumps to **Oct F3-E4**, the FM-1’s first 12 keys at its normal octave. The **T Oct** knob shows the pads’ range, for example `Oct C2-B2` or `Oct F3-E4` (`Fol F3-E4` when it follows incoming notes).

| Pad | What it does |
| --- | --- |
| **Note pads** | In **HOLD**, tap once to start a note and again to stop it. In **PLAY**, the note sounds while you hold the pad. |
| **OCT − / OCT +** | Move the pads down or up one octave (−1 to 9). |
| **HOLD / PLAY** | Switch the selected target’s mode. This stops that target’s notes. |
| **ALL OFF** | Stop every note on the selected target, in every octave. |

| Knob | What it sets | Starts at |
| --- | --- | --- |
| **T Oct** (or **F Oct**) | The pads’ range, shown as `Oct C2-B2` (or `Fol C2-B2`) | C2–B2 |
| **Fix V** | Velocity of touch notes, and of keyboard notes with **FIXED VEL** | 100 |
| **Target** | The selected target (MIDI channel) | 1 |
| **HOLD / PLAY** | The selected target’s mode, with its number (`T1 HOLD`) | T1 HOLD |

**Pad colours**

| Colour | Meaning |
| --- | --- |
| Beige / lavender | A natural / a sharp, not sounding |
| White (lit) | Sounding on the selected target |
| Magenta, tagged **[T2]**, **[T2,3]**… | Sounding on other targets, all named (up to three, then **+**). A lit pad shows the tag too when other targets also play it. |
| Yellow | The key is held down on your MIDI keyboard |
| Light blue / red | Controls / stop and panic |

**The header** shows what you play and what Drone Keys sends:

```text
T1 | Active 2/5 | HW B3 IN 100 OUT 40 PRESSED
```

| Part | Meaning |
| --- | --- |
| **T1** | Target 1 is selected. |
| **Active 2/5** | 2 notes sound on T1, 5 on all targets. |
| **HW B3** | The last note from your keyboard. |
| **IN 100 / OUT 40** | The velocity it arrived with / the velocity Drone Keys sent. **OUT --** means no new note was sent (for example, the key stopped a held note). |
| **PRESSED / RELEASED** | Whether that key is still down. |

### Settings

| Pad or knob | Choices |
| --- | --- |
| **HW IN** | ON: your keyboard plays notes. OFF: it is only monitored. |
| **HW VEL / FIXED VEL** | Keyboard notes keep their velocity, or use **Fix V**. |
| **INDEP OCT / FOLLOW OCT** | The pads stay in their octave, or jump to the octave of the last keyboard note. |
| **START C / START F** | Where the note pads start. |
| **TARGET OFF / PANIC ALL** | Stop the selected target / stop every target. |
| **In Ch** knob | The MIDI channel your keyboard sends on (1–16). |
| **Fix V** knob | Fixed velocity (1–127). |
| **Tgts** knob | How many targets you use (1–16). See [Targets](#targets). |

### Hardware monitor

A read-only view of your keyboard: the last note, its velocity and how many keys are down. It works even with **HW IN** off. Yellow pads are keys held down; magenta marks the last key released.

## Targets

A **target** is one MIDI channel with its own notes and its own HOLD/PLAY mode. Target 1 sends on channel 1, target 2 on channel 2, and so on.

- **How many:** set **Tgts** in Drone Keys’ settings (1–16, default 4). The host and the keyboard do not set it. Lowering it stops the notes on the targets you remove.
- **Which one plays:** the **Target** knob (or a learned control, see [CC Learn](#midi-cc-learn)). New notes go to the selected target.
- **Layers stay:** switching targets or octaves leaves sounding notes alone. In PLAY, a note always stops on the target where it started.

### Routing in AUM

**One synth:** leave **Target** at 1.

```text
Drone Keys ──► Synth ──► Effects
```

**Several synths from one Drone Keys** (one target each):

```text
                ┌── Ch 1 ──► Bass
Drone Keys ─────┼── Ch 2 ──► Pad
                └── Ch 3 ──► Lead
```

1. In AUM’s **MIDI matrix**, connect Mozaic to all three synths.
2. Tap each synth’s name to open its MIDI filter and let it receive only its channel: **1** for Bass, **2** for Pad, **3** for Lead.
3. In Drone Keys’ settings, set **Tgts** to **3**.
4. Latch a bass note on T1 and a chord on T2, then select T3 in **PLAY** for the lead. **ALL OFF** on T2 removes only the chord.

**Separate Drone Keys per synth:** load one Mozaic per synth and route each to its own synth. Each can stay on target 1.

**A MIDI keyboard:** route it to Mozaic only (not straight to the synths, or notes play twice). Set **In Ch** to the keyboard’s channel and turn **HW IN** on.

## MIDI CC Learn

Control Drone Keys from knobs, faders or buttons on a MIDI controller.

1. In AUM, route the controller to Mozaic.
2. Open **Settings → CC SETUP** and check that **CC IN** is on.
3. Tap a **LEARN** pad, then move or press the control. The pad below shows the learned CC and channel (`CLR 102 CH 1`).
4. Tap **CLR** to remove a mapping. **PAGE** moves between the three pages.

| Page | Action | What it does |
| --- | --- | --- |
| 1 | **HOLD** | Selected target to HOLD |
| 1 | **PLAY** | Selected target to PLAY |
| 1 | **OFF** | Stop the selected target |
| 1 | **PANIC** | Stop every target |
| 2 | **TARGET** | Choose the target by position (knob or fader, 0–127) |
| 2 | **TGT + / TGT −** | Next / previous target |
| 2 | **MODE** | Switch HOLD ↔ PLAY (handy with a single button) |
| 3 | **OCT + / OCT −** | Pads up / down one octave |

Good to know:

- **TARGET** follows a knob or fader. **All the others are buttons:** they fire once each time the value goes from below 64 to 64 or above.
- One control does one action. Learning it again moves it to the new action.
- Drone Keys remembers each control’s MIDI channel. The CC monitor (bottom pads) shows the last CC from any channel; **NO CC YET** means none has arrived.
- **CC IN** works whether **HW IN** is on or off.

## Using an M-VAVE FM-1

The FM-1 works as a keyboard for Drone Keys over USB-C (tested with FMini-1 v2.6.0 and the fork below). FMini-1 sends every key at velocity 100, so **FIXED VEL** with your own **Fix V** gives you velocity control. With the FMini-1 fork, its knobs can also control Drone Keys.

### Setup

1. **Silence the FM-1** if you only want it as a controller: in FMini-1’s **PRESET SETTINGS**, set **VOLUME** to **0** and save that preset.
2. **Route it:** in AUM, connect the FM-1’s MIDI to Mozaic only.
3. **Match the pads:** in Drone Keys’ settings, choose **START F**: the knob jumps to **Oct F3-E4**. The pads now mirror the FM-1’s first 12 keys at its normal octave: its first C lights the C4 pad.

### Knobs as controls

The official FMini-1 does not send CCs from the knobs. The [FMini-1 fork](https://github.com/Marcos-A/fmini-1/tree/fm1-knob-cc-out) adds two settings in **GLO → MIDI SETTINGS**:

| FM-1 setting | Choices |
| --- | --- |
| **KNOB CC OUT** | OFF, or the MIDI channel the knobs send on |
| **KNOB CC MODE** | For each of KNOB 1–4: **SMOOTH** (a 0–127 value, CC 102–105) or **BUTTON** (one press per click: CC 102–105 turning right, CC 106–109 turning left) |

A **BUTTON** knob is two Drone Keys buttons, one per direction. A layout that works well, with all four knobs on BUTTON:

| FM-1 knob | Turn right | Turn left |
| --- | --- | --- |
| KNOB 1 | TGT + | TGT − |
| KNOB 2 | HOLD | PLAY |
| KNOB 3 | PANIC | OFF |
| KNOB 4 | OCT + | OCT − |

To learn one, tap the LEARN pad and give the knob **one click** in that direction. For **TARGET** (choosing by position), use a **SMOOTH** knob instead.

**A knob action works once, then stops?** That knob is in **SMOOTH** on the FM-1 (GLO → MIDI SETTINGS → KNOB CC MODE): it fires only when its value passes 64 upwards, and it never sends the left-turn CC. Set it to **BUTTON**.

> [!TIP]
> AUM’s **Settings → Mic & Speaker → Output Route** set to the iPad’s speakers avoided the latency heard over AirPlay with the FM-1 connected.

## Good to know

- Switching **HOLD / PLAY** stops the selected target’s notes. A HOLD or PLAY control on a target already in that mode does nothing.
- Stopping the host’s transport stops every note.
- Saved sessions keep your settings and CC mappings, but drones do not restart on reload.
- Effects with long tails can keep sounding after the notes stop.
- MIDI cannot tell Drone Keys about a keyboard’s octave buttons until you play the next note.

## Testing and compatibility

| What | Coverage |
| --- | --- |
| **iPad tests in AUM (1.1)** | Touch and keyboard together, HOLD and PLAY, multi-octave drones, independent and following octaves, per-target modes, switching targets with keys down, Note Off routing, release and panic. |
| **Input and session tests in AUM (1.1)** | Hardware monitor, HW IN off, session save and restore, transport stop, incoming and fixed velocity. |
| **Simulation (1.1)** | Randomized runs of 3,000 events plus targeted checks of note ownership, octaves, CC mappings and velocity reporting, outside Mozaic. |
| **CC Learn with an FM-1 (1.1)** | MODE, OFF, TARGET and PANIC learned from the FM-1’s knobs on the FMini-1 fork. |
| **iPad tests in AUM (1.2)** | **START F** and **START C**, the new pad order, the range label (`Oct F3-E4`), the `T1 HOLD` label, other targets in magenta with all their tags (`[T2,3,4+]`); OCT ±, OFF / PANIC, TARGET and HOLD / PLAY learned from FM-1 knobs (BUTTON mode). |
| **Still to verify (1.2)** | TGT ± and MODE from a learned control; other hosts and devices. |

## Resources and contributions

[Mozaic manual](https://ruismaker.com/manuals/mozaic.pdf) · [AUM guide](https://www.kymatica.com/aum/help) · [Version history](CHANGELOG.md)

[Report an issue](https://github.com/Marcos-A/drone-keys/issues) with your device, firmware, host, routing and the steps that cause the problem. For stuck notes, include the target, the mode and the header readout.

**License:** none specified yet. Please contact the maintainer before redistributing or adapting the script.
