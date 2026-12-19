<div align="center">

# Drone Keys

**A MIDI latch keyboard for Mozaic on iPhone and iPad**

[**Download v1.0**](https://github.com/Marcos-A/drone-keys/releases/download/v1.0.0/DroneKeys-v1.txt) · [View script](DroneKeys-v1.txt) · [Controls](#controls) · [Changelog](CHANGELOG.md)

</div>

Build a drone one note at a time. Tap a bass note, move up an octave and add a fifth. Both notes keep sounding while you shape the synth, ride the feedback or bring in another instrument.

**Stable release · v1.0** — Tested in Mozaic and AUM by the project owner.

## Quick start in AUM

You'll need [Mozaic Plugin Workshop](https://ruismaker.com/), an AUv3 host and a MIDI instrument. The instrument produces the sound. You can play entirely from the touchscreen.

1. **Load the instrument.** Add a synth to an audio channel and Mozaic to a MIDI channel.
2. **Connect MIDI.** Route Mozaic’s output to the synth. Set the synth to receive on channel **1**.
3. **Load the script.** Copy all of [DroneKeys-v1.txt](DroneKeys-v1.txt) into Mozaic’s code editor, replacing its contents. Tap **Upload**.

### Play your first drone

| Tap | What you should hear |
| --- | --- |
| **C2** | A low C continues after you lift your finger. |
| **OCT +** then **G3** | A higher G joins the C. The active count reads **2**. |
| **G3** again | The G stops. The C continues in the lower octave. |
| **ALL OFF** | The remaining note stops. |

## Controls

| Control | How to use it |
| --- | --- |
| **12 note pads** | Play one chromatic octave. Lit pads show active notes in the visible octave. The count includes every octave. |
| **HOLD / PLAY** | Tap to switch modes. In **HOLD**, tap once to start a note and again to stop it. In **PLAY**, lift your finger to stop it. |
| **OCT − / OCT +** | Move down or up an octave. Held notes continue in **HOLD**. In **PLAY**, changing octave releases active notes. |
| **ALL OFF** | Release all notes across octaves and reset sustain on the output channel. |

The four knobs run left to right.

| Octave | Velocity | MIDI channel | Mode |
| :---: | :---: | :---: | :---: |
| −1 to 9 | 1–127 | 1–16 | HOLD or PLAY |
| **C2** at startup | **100** | **1** | **HOLD** |

C4 is MIDI note 60. Pads marked `--` fall above MIDI note 127.

> [!TIP]
> Changing mode or MIDI channel releases active notes. Stopping the host transport also releases them. Reloading a saved session restores settings and starts with no notes held.

## Layer two instruments

Use one Mozaic instance per instrument. Route each instance only to its own synth so you can change one layer while the other continues.

| Instance | MIDI destination | Try this |
| --- | --- | --- |
| Drone Keys 1 | Bass synth | Latch C2 and slowly open the filter. |
| Drone Keys 2 | Pad synth | Latch G3 and D4, then fade in a long reverb. |

## Troubleshooting

<details>
<summary><strong>The pads light up but I hear nothing</strong></summary>

Check that Mozaic’s MIDI output reaches the instrument, that both use the same MIDI channel and that the instrument’s audio channel is audible.

</details>

<details>
<summary><strong>A note is sounding but no pad is lit</strong></summary>

Check the active count. A note may be held in another octave. Return to that octave to toggle the note off, or tap **ALL OFF** to clear the entire keyboard.

</details>

---

[Mozaic manual](https://ruismaker.com/manuals/mozaic.pdf) · [Release notes](https://github.com/Marcos-A/drone-keys/releases/tag/v1.0.0) · [v1.1 testing branch](https://github.com/Marcos-A/drone-keys/tree/testing/v1.1)
