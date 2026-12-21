<div align="center">

# Drone Keys

**A MIDI keyboard that holds notes for you, for Mozaic on iPad and iPhone**

Designed around the [M-VAVE FM-1](#using-an-m-vave-fm-1), works with any MIDI keyboard

[**Download v1.3**](https://github.com/Marcos-A/drone-keys/releases/download/v1.3.0/DroneKeys-v1.3.txt) · [Install](#install) · [First sound](#your-first-sound) · [Main screen](#the-main-screen) · [Targets](#targets-several-synths-at-once) · [CC Learn](#control-it-from-knobs-and-buttons-cc-learn) · [FM-1](#using-an-m-vave-fm-1) · [Saving](#saving-your-setup) · [Problems](#troubleshooting) · [Changelog](CHANGELOG.md)

</div>

Tap a note and it keeps sounding until you tap it again. Hold a low C on one synth, add a chord on another and play a melody over both, with your hands free for the filter, the feedback or the reverb.

Built for drone, dark ambient and experimental music: slow soundscapes, industrial textures, noise and power electronics.

<!-- Add a screenshot of the main keyboard in AUM here when available. -->

## What you need

| You need | What it is |
| --- | --- |
| An iPad or iPhone | Drone Keys was tested on an iPad. |
| [Mozaic](https://apps.apple.com/us/app/mozaic-plugin-workshop/id1457962653) (paid app) | A plugin that runs small scripts. Drone Keys is one of those scripts. |
| A **host**, such as [AUM](https://apps.apple.com/us/app/aum-audio-mixer/id1055636344) (paid app) | An app that loads plugins and connects them to each other. This guide uses AUM. |
| A synth plugin (AUv3) | Any instrument app that loads inside AUM. Drone Keys makes no sound itself: it tells the synth which notes to play. |
| Optional: a MIDI keyboard or controller | To play or control Drone Keys with real keys and knobs. |

### Words used in this guide

| Word | Meaning |
| --- | --- |
| **MIDI** | Messages that say “play this note”, “stop it”, “turn this knob”. Drone Keys sends and receives MIDI, never sound. |
| **Channel** | MIDI has 16 channels (1–16). A synth set to channel 2 plays only what is sent on channel 2. |
| **Target** | The channel Drone Keys is playing on right now: T1 is channel 1, T2 is channel 2… |
| **HOLD / PLAY** | HOLD: a tapped note keeps sounding until you tap it again. PLAY: a note sounds only while you hold it, like a piano. |
| **Velocity** | How hard a note is played (1–127). Most synths play louder with more velocity. |
| **CC** | A MIDI knob or button message. **CC Learn** links one of your knobs or buttons to an action in Drone Keys. |

## Install

1. **Copy the script.** Open [DroneKeys-v1.3.txt on GitHub](DroneKeys-v1.3.txt) and tap the **Copy raw file** button (two overlapping squares) above the code. This copies the whole script.
2. **Open Mozaic inside AUM.** In AUM, tap **+** to add a **MIDI** channel, tap its empty slot and choose **Mozaic**.
3. **Paste the script.** In Mozaic’s lower panel, open **CODE**, select everything already there, paste over it and tap **UPLOAD**. The log says **Script loaded.** and the pads appear.
4. **Save it.** Tap **SAVE** at the top of Mozaic and name the preset **Drone Keys**. Next time, open it with **PRESETS**.

> [!NOTE]
> Run Mozaic inside a host such as AUM. The standalone Mozaic app can edit and save the script, but MIDI from keyboards and controllers does not reach it.

## Your first sound

1. **Add a synth.** In AUM, tap **+** to add an **audio** channel and load a synth in its first slot.
2. **Connect them.** Open AUM’s **MIDI routing** matrix and connect **Mozaic**’s output to the synth. Let the synth receive channel **1** (or all channels).
3. **Play.** The main screen starts on target **T1** in **HOLD**. Tap **C2**: it keeps sounding.
4. **Add a note.** Tap **OCT +** (the pads now read C3 to B3) and tap **G3**. Both notes sound.
5. **Stop.** Tap **G3** again to stop it. Tap **ALL OFF** to stop everything on T1.

No sound? See [Troubleshooting](#troubleshooting).

## The four screens

| Screen | How to open it | What it is for |
| --- | --- | --- |
| **Main** | Opens with the preset | Play, change octave, choose the target |
| **Settings** | Tap **SHIFT** (under the pads) | Keyboard input, velocity, octave and pad options |
| **CC setup** | Settings → **CC SETUP** | Link your knobs and buttons (CC Learn) |
| **Hardware monitor** | Settings → **HW MONITOR** | See what your MIDI keyboard sends, without playing it |

**BACK** goes up one level. **SHIFT** always returns to the main screen.

## The main screen

Twelve notes, six a row, with the controls at the end of each row:

```text
START C   C   C#  D   D#  E   F    OCT-  OCT+
          F#  G   G#  A   A#  B    HOLD  ALL OFF

START F   F   F#  G   G#  A   A#   OCT-  OCT+
          B   C   C#  D   D#  E    HOLD  ALL OFF
```

The pads start on C (the default) or on F, chosen in settings. START F suits keyboards whose lowest key is F, such as the [M-VAVE FM-1](#using-an-m-vave-fm-1).

### Pads

| Pad | What it does |
| --- | --- |
| **Notes** | In **HOLD**, tap once to start a note and again to stop it. In **PLAY**, the note sounds while your finger is on the pad. |
| **OCT − / OCT +** | Move the pads one octave down or up. Notes already sounding keep sounding. |
| **HOLD / PLAY** | Switch the target’s mode. This stops that target’s notes. |
| **ALL OFF** | Stop every note on the target, in every octave. |

### Knobs

Drag a knob up or down to turn it. **Oct** and **Target** are on top, **HOLD / PLAY** and **Fix V** below.

| Knob | What it shows and sets | Starts at |
| --- | --- | --- |
| **Oct** | The notes on the pads, for example `Oct C2-B2`. It reads `Fol` when the octave follows your keyboard. | C2–B2 |
| **Target** | Which target (channel) new notes go to | 1 |
| **HOLD / PLAY** | The target’s mode, with its number: `T1 HOLD` | T1 HOLD |
| **Fix V** | The velocity of the notes you tap | 100 |

### Colours

| Colour | Meaning |
| --- | --- |
| Beige / lavender | A natural note / a sharp, silent |
| White | Sounding on the selected target |
| Magenta, with a tag such as **C3 [T2]** | Sounding on other targets, all named: **[T2,4]**. After three, a **+**. A white pad gets the tag too when other targets also play it. |
| Yellow | Held down on your MIDI keyboard |
| Light blue / red | Controls / stop |

### The line above the pads

```text
T1 | Active 2/5 | HW B3 IN 100 OUT 40 PRESSED
```

| Part | Meaning |
| --- | --- |
| **T1** | Target 1 is selected. |
| **Active 2/5** | 2 notes sound on T1, 5 on all targets together. |
| **HW B3** | The last note from your MIDI keyboard (**HW --**: none yet). |
| **IN 100 OUT 40** | The velocity that note arrived with, and the one Drone Keys sent. **OUT --**: no new note was sent (for example, the key stopped a held note). |
| **PRESSED / RELEASED** | Whether that key is still down. |

## Settings

Tap **SHIFT** to open them.

| Pad or knob | What it does |
| --- | --- |
| **HW IN ON / OFF** | ON: your MIDI keyboard plays notes. OFF: it is only shown in the monitor. |
| **HW VEL / FIXED VEL** | Keyboard notes keep their own velocity, or all use **Fix V**. |
| **INDEP OCT / FOLLOW OCT** | The pads stay where you put them, or jump to the octave of the last keyboard note. |
| **START C / START F** | The note the pads start on. Choosing START F jumps to **F3–E4**. |
| **CC SETUP** | Opens [CC Learn](#control-it-from-knobs-and-buttons-cc-learn). |
| **HW MONITOR** | Opens the hardware monitor. |
| **TARGET OFF / PANIC ALL** | Stop the selected target / stop every target. |
| **In Ch** knob | The channel your MIDI keyboard sends on (1–16). |
| **Tgts** knob | How many targets you use (1–16). See [Targets](#targets-several-synths-at-once). |
| **Fix V** knob | The fixed velocity (1–127), bottom right as on the main screen. |

The **hardware monitor** shows the last note from your keyboard, its velocity and how many keys are down, even with **HW IN** off. Yellow pads are keys held down; magenta is the last key released.

## Targets: several synths at once

A **target** is one MIDI channel with its own notes and its own HOLD / PLAY mode. T1 plays on channel 1, T2 on channel 2, and so on.

- **How many:** set **Tgts** in settings (1–16, default 4). Lowering it stops the notes on the targets you remove.
- **Which one plays:** turn the **Target** knob. New notes go to the selected target.
- **Layers stay:** changing target or octave never stops sounding notes. In PLAY, a note stops on the target where it started.

### One synth

Leave **Target** on 1. That’s all.

```text
Drone Keys ──► Synth
```

### Several synths

```text
                ┌── Ch 1 ──► Bass
Drone Keys ─────┼── Ch 2 ──► Pad
                └── Ch 3 ──► Lead
```

1. In AUM’s MIDI routing matrix, connect Mozaic to all three synths.
2. Set each synth to receive only its own channel: **1** for Bass, **2** for Pad, **3** for Lead. In AUM, tap the synth’s name to find its MIDI channel filter.
3. In Drone Keys’ settings, set **Tgts** to **3**.
4. Hold a bass note on T1 and a chord on T2, then switch T3 to **PLAY** for the melody. **ALL OFF** on T2 stops only the chord.

You can also load one Mozaic per synth, each with its own Drone Keys on target 1.

## Play from a MIDI keyboard

1. Connect the keyboard (USB or Bluetooth) and, in AUM’s MIDI routing matrix, send it to **Mozaic only**. Sent straight to the synths as well, every note would play twice.
2. In Drone Keys’ settings, set **In Ch** to the keyboard’s channel and turn **HW IN** on.
3. Keys follow the target’s mode: in HOLD a key starts a note and the next press of that key stops it; in PLAY it sounds while held.

## Control it from knobs and buttons (CC Learn)

1. In AUM, send your controller to Mozaic.
2. Open **Settings → CC SETUP** and check that **CC IN ON** is lit.
3. Tap a **LEARN** pad, then move the knob or press the button. The pad below it shows what was learned, for example `CLR 102 CH 1`.
4. Tap that **CLR** pad to forget it. **PAGE** shows the next four actions.
5. **Save** when you’re done (see [Saving your setup](#saving-your-setup)), so you never have to learn them again.

| Page | Action | What it does |
| --- | --- | --- |
| 1 | **HOLD** | Put the target in HOLD |
| 1 | **PLAY** | Put the target in PLAY |
| 1 | **OFF** | Stop the target’s notes |
| 1 | **PANIC** | Stop every target |
| 2 | **TARGET** | Choose the target with a knob or fader |
| 2 | **TGT + / TGT −** | Next / previous target |
| 2 | **MODE** | Switch between HOLD and PLAY (one button for both) |
| 3 | **OCT + / OCT −** | Move the pads one octave up / down |

- **TARGET** follows the knob’s position. **Every other action is a button:** it acts once each time the control goes from its lower half to its upper half (from below 64 to 64 or above).
- One control does one action. Learning it again moves it to the new one.
- The bottom pads of CC SETUP show the last CC received and its channel. **NO CC YET** means nothing has arrived: check the routing.
- **CC IN** works whether **HW IN** is on or off.

## Using an M-VAVE FM-1

The FM-1 is a small keyboard with knobs. With the [FMini-1](https://ruppert.github.io/fmini-1/) firmware it works as a MIDI keyboard for Drone Keys over USB-C. It sends every key at velocity 100, so turn on **FIXED VEL** and use **Fix V** to choose the velocity.

### Setup

1. **Silence the FM-1** if you only want it as a controller: in FMini-1’s **PRESET SETTINGS**, set **VOLUME** to **0** and save that preset.
2. **Route it:** in AUM, send the FM-1’s MIDI to Mozaic only.
3. **Match the pads:** in Drone Keys’ settings, choose **START F**. The pads jump to **F3–E4**, the FM-1’s first 12 keys: its first C lights the C4 pad.

### The FM-1’s knobs as controls

The official FMini-1 does not send MIDI from its knobs. [FMini-1 Plus](https://github.com/Marcos-A/fmini-1/releases/latest), an unofficial edition of FMini-1, adds two settings in **GLO → MIDI SETTINGS**:

| FM-1 setting | Choices |
| --- | --- |
| **KNOB CC OUT** | OFF, or the MIDI channel the knobs send on |
| **KNOB CC MODE** | For each of KNOB 1–4: **SMOOTH** (a position, 0–127, on CC 102–105) or **BUTTON** (one press per click: CC 102–105 turning right, CC 106–109 turning left) |

> [!NOTE]
> To install FMini-1 Plus, download `fmini-1-fm1-2.6.8-plus.1.fwsc` from its [release page](https://github.com/Marcos-A/fmini-1/releases/latest) and flash it with M-Flasher, as with the official FMini-1.

A **BUTTON** knob gives you two buttons, one per direction. A layout that works well, with all four knobs on BUTTON:

| FM-1 knob | Turn right | Turn left |
| --- | --- | --- |
| KNOB 1 | TGT + | TGT − |
| KNOB 2 | HOLD | PLAY |
| KNOB 3 | PANIC | OFF |
| KNOB 4 | OCT + | OCT − |

To learn one, tap the **LEARN** pad and give the knob **one click** in that direction. For **TARGET**, which follows a position, set that knob to **SMOOTH** instead.

## Saving your setup

You don’t need to set things up again every time. Save once, and Drone Keys remembers its settings and learned controls:

| Save | What it keeps | Open it next time |
| --- | --- | --- |
| **The AUM session** | Everything: Drone Keys with its settings and learned controls, your synths and the MIDI routing | Open the session in AUM |
| **The Mozaic preset** (**SAVE** at the top of Mozaic) | Drone Keys’ settings and learned controls | **PRESETS** in any Mozaic |

- Anything you change **after** the last save is lost if you close without saving again.
- A new, empty Mozaic with the script pasted in starts from scratch: open your saved preset or session instead.
- Notes don’t restart when you open a session: start your drones again.
- The FM-1’s own settings (KNOB CC OUT, KNOB CC MODE) are stored on the FM-1 and survive a restart.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| **No sound** | Mozaic’s output is connected to the synth in AUM’s MIDI routing matrix; the synth receives the target’s channel (T1 = channel 1); the synth’s volume and AUM’s channel fader are up. |
| **No sound, but the header counts notes** | AUM’s output: in AUM’s settings, choose the speaker or interface you are listening to. |
| **Every keyboard note plays twice** | The keyboard is connected to the synth as well as to Mozaic. Connect it to Mozaic only. |
| **The keyboard does nothing** | **HW IN** is on; **In Ch** matches the keyboard’s channel; the keyboard reaches Mozaic in AUM (open **HW MONITOR** and play: the pads should light). Standalone Mozaic receives no MIDI. |
| **Mozaic’s MIDI light stays dark, though the keyboard is connected to it** | AUM shows the keyboard playing in the routing matrix, but passes nothing on: its link to the keyboard went stale, for example after another MIDI device was plugged in. Quit AUM completely (swipe it away), unplug the keyboard and plug it back in, open the session, tap the keyboard → Mozaic connection off and on again, then save the session. If it still fails, test in a new, empty session, then restart the device. |
| **A learned control does nothing** | CC SETUP’s bottom pads show it arriving, and **CC IN** is on. HOLD and PLAY do nothing on a target already in that mode. |
| **A FM-1 knob action works once, then stops** | That knob is on **SMOOTH**. Set it to **BUTTON** in GLO → MIDI SETTINGS → KNOB CC MODE. |
| **The FM-1’s keys don’t match the pads** | Choose **START F** in settings, or turn **Oct** to **F3–E4**. |
| **My learned controls are gone** | They were learned after the last save, or Drone Keys was pasted into a new Mozaic. Open your saved preset or session; see [Saving your setup](#saving-your-setup). |
| **A note won’t stop** | **ALL OFF** stops the selected target; **PANIC ALL** (settings) stops everything. Stopping AUM’s transport stops every note too. |
| **Delay in the sound over AirPlay** | In AUM’s settings, send the output to the device’s speakers or a wired interface. |

## Good to know

- Switching **HOLD / PLAY** stops that target’s notes.
- Effects with long tails keep sounding after the notes stop.
- A keyboard’s octave buttons send no MIDI: Drone Keys only sees the change when you play the next note.

## Updating from an older version

Open your saved Drone Keys preset, paste the new script into **CODE** over the old one, tap **UPLOAD** and **SAVE**. Your settings and learned controls stay; from 1.1, the actions new in 1.2 start unlearned. In 1.3 the knobs moved: **Oct** and **Target** on top, **HOLD / PLAY** and **Fix V** below. See the [changelog](CHANGELOG.md) for what changed.

## Testing and compatibility

| What | Coverage |
| --- | --- |
| **iPad in AUM (1.1)** | Touch and keyboard together, HOLD and PLAY, drones over several octaves, independent and following octaves, a mode per target, switching targets with keys down, Note Off routing, release and panic; the hardware monitor, HW IN off, saving and reopening sessions, transport stop, incoming and fixed velocity. |
| **Simulation (1.1)** | Randomized runs of 3,000 events plus targeted checks of note ownership, octaves, CC mappings and velocity reporting, outside Mozaic. |
| **iPad in AUM with an FM-1 (1.2)** | START C and START F, the pad layout, the `Oct F3-E4` and `T1 HOLD` labels, other targets’ tags (`[T2,3,4+]`); all ten CC actions learned from the FM-1’s knobs. |
| **iPad in AUM (1.3)** | The new knob layout on the main and settings pages: each knob sets the value on its own label. |
| **Not yet tested** | Other hosts, iPhone, other keyboards and controllers. |

## Resources and contributions

[Mozaic manual](https://ruismaker.com/manuals/mozaic.pdf) · [AUM guide](https://www.kymatica.com/aum/help) · [Version history](CHANGELOG.md)

[Report an issue](https://github.com/Marcos-A/drone-keys/issues) with your device, host, controller, how things are connected and the steps that cause the problem. For a note that won’t stop, include the target, its mode and the line above the pads.

**License:** none specified yet. Please contact the maintainer before redistributing or adapting the script.
