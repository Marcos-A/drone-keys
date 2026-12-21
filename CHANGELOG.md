# Changelog

## Unreleased

- Knobs: **Oct** and **Target** on top, **HOLD/PLAY** and **Fix V** below. In settings, **In Ch** and **Tgts** on top, **Fix V** bottom right as on the main page.

## 1.2.0

- Learn six more MIDI CC actions: HOLD and PLAY set the selected target’s mode, TGT + and TGT − step through the targets, OCT + and OCT − move the touch octave.
- CC SETUP shows the ten actions on three pages, the most used first; **PAGE** steps through them.
- The main page shows six notes a row, with OCT − / OCT + at the end of the top row and HOLD / ALL OFF at the end of the bottom row.
- **START F** in settings starts the pads at F, like the FM-1’s keys, and jumps to F3-E4; **START C** is the default.
- The HOLD/PLAY knob names its target (**T2 HOLD**): each target has its own mode.
- The **T Oct** knob shows the pads’ range (for example **Oct C2-B2**, **Oct F3-E4**; **Fol** when it follows incoming notes) instead of an octave number.
- Notes sounding on other targets show on the pads in magenta, with every target playing them (for example **C3 [T2]**, **C3 [T2,4]**; past three, **+**); the selected target’s notes stay lit and get the tag too.
- Projects saved with 1.1 keep their four mappings; the new actions start unmapped.

## 1.1.0

- Play from touch and external MIDI together, with incoming or fixed velocity and independent or following octaves.
- Layer up to 16 targets with individual HOLD/PLAY modes and release notes on their original channel after switching targets.
- Release one target with ALL OFF or all targets with PANIC ALL.
- Monitor physical key presses and actual Note On velocities on the updated keyboard and dedicated hardware screen.
- Learn channel-specific MIDI CC controls for mode, release, target selection and panic.


## 1.0.0

First stable release, tested by the project owner in Mozaic and AUM.

- Play 12 chromatic pads in PLAY mode or latch notes across octaves in HOLD mode.
- Adjust octave, velocity and MIDI output channel for each instance.
- See the active note count and release notes across all octaves with ALL OFF.
