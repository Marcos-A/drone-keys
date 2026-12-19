# DroneKeys

MIDI scripts for [Mozaic Plugin Workshop](https://ruismaker.com/) on iOS and iPadOS.

## [Drone Keys v1.0](DroneKeys-v1.txt)

Play a 12-pad chromatic keyboard in AUM or build a drone across several octaves. Drone Keys generates MIDI from its pads, so you only need a receiving instrument.

### Set up in AUM

1. Load a software instrument in AUM and add Mozaic to a MIDI channel.
2. Route Mozaic’s MIDI output to the instrument. The script starts on MIDI channel 1.
3. Open [DroneKeys-v1.txt](DroneKeys-v1.txt) and copy the entire script. Replace the contents of Mozaic’s code editor with the script and tap **Upload**.
4. Tap **C2**. The note should keep sounding after you lift your finger. Tap **OCT +**, then **G3**. The active count should now show two notes. Tap **ALL OFF** to silence both.

Use a separate Mozaic instance for each instrument. See the [Mozaic manual](https://ruismaker.com/manuals/mozaic.pdf) for more on the editor and presets.

### Controls

| Control | What it does |
| --- | --- |
| HOLD / PLAY | Tap to switch modes. In HOLD, tap a note to start or stop it. In PLAY, lift your finger to stop the note. |
| OCT − / OCT + | Move one octave down or up. Held notes continue in HOLD. In PLAY, changing octave releases active notes. |
| ALL OFF | Release notes across all octaves and send sustain off and all notes off on the current MIDI channel. |
| Four knobs | Set octave, velocity, MIDI output channel and mode, from left to right. |

The initial settings are **C2**, velocity **100**, channel **1** and **HOLD**. C4 is MIDI note 60. Changing mode or channel, or stopping the host, releases active notes. Reloading restores settings without restarting held notes.
