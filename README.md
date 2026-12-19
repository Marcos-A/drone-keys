<div align="center">

# Drone Keys

**A MIDI latch keyboard for Mozaic on iPhone and iPad**

[**Open v1.1 script**](DroneKeys-v1.1.txt) · [Controls](#controls) · [Test checklist](#test-checklist) · [Changelog](CHANGELOG.md)

</div>

Latch a low note on one synth, switch to another and play over it from a hardware keyboard. Drone Keys v1.1 adds external MIDI input, independent control of up to 16 instruments and MIDI CC Learn.

> [!WARNING]
> **v1.1 is in testing.** The project owner reports simulation tests. Full testing in Mozaic and with physical hardware is pending. For live use, choose [stable v1.0](https://github.com/Marcos-A/drone-keys/releases/tag/v1.0.0) and its [setup guide](https://github.com/Marcos-A/drone-keys/blob/main/README.md).

## Quick start in AUM

You'll need [Mozaic Plugin Workshop](https://ruismaker.com/), an AUv3 host and a MIDI instrument. A hardware keyboard is optional.

1. **Load Mozaic** on a MIDI channel. Copy all of [DroneKeys-v1.1.txt](DroneKeys-v1.1.txt) into the code editor, replacing its contents. Tap **Upload**.
2. **Route the output** to your instruments. Each target corresponds to a MIDI channel. Set each instrument to receive only its own channel.
3. **Tap SHIFT** and set **Targets** to the number of instruments. For a hardware keyboard, route its MIDI to Mozaic, enable **HW IN** and match **Input Ch** to the keyboard.
4. **Tap BACK** to play. Turn the third knob to switch targets.

### Try two layers

| Target | Receiver | Try this |
| --- | --- | --- |
| **T1** | Bass synth on channel 1 | Tap **C2** in HOLD. |
| **T2** | Pad synth on channel 2 | Tap **G3** in HOLD. The bass should continue. |

The display shows the selected target and two counts. `T2 | Active: 1/2` means one active note on target 2 and two across all targets.

## Controls

| Main page | Action |
| --- | --- |
| **12 note pads** | Tap to latch or release a note in HOLD. In PLAY, lift your finger to release it. |
| **OCT − / OCT +** | Shift the touchscreen octave. External notes keep their original pitch. |
| **HOLD / PLAY** | Change the selected target’s mode and release its notes. |
| **ALL OFF** | Release only the selected target. |
| **Knobs 1–4** | Set octave, fixed velocity, target and target mode. |

| SHIFT page | Action |
| --- | --- |
| **HW IN** | Enable or disable external notes. |
| **HW VEL / FIXED VEL** | Use incoming velocity or the velocity knob. |
| **TARGET OFF** | Release the selected target from the settings page. |
| **PANIC ALL** | Release notes on every target. |
| **Knobs 1–3** | Set input channel, fixed velocity and target count. |

**Defaults** · C2 · velocity 100 · HOLD · target 1 of 4 · hardware input on channel 1 · hardware velocity

## MIDI CC Learn

Tap **SHIFT**, select a Learn pad and move a control on your MIDI device. Check the incoming CC number and value on the settings page. Use **CLR CC** to remove a mapping.

| Learn pad | Expected response |
| --- | --- |
| **LEARN MODE** | Toggle HOLD and PLAY on the selected target. |
| **LEARN OFF** | Release the selected target. |
| **LEARN TARGET** | Map values 0–127 across the configured targets. |
| **LEARN PANIC** | Release every target. |

For MODE, OFF and PANIC, send a value below 64 followed by a value of 64 or higher to trigger the action.

## Test checklist

These checks describe expected behavior. Record the host, device and MIDI channels when reporting a failure.

- [ ] Latch a note on each target. **ALL OFF** should silence only the selected target.
- [ ] With notes on two targets, tap **SHIFT → PANIC ALL**. Both counts should reach zero.
- [ ] In PLAY, hold a hardware key, change targets and release it. The original instrument should stop.
- [ ] In PLAY, sound the same pitch from the touchscreen and keyboard. Release one source, then the other. The note should stop on the final release.
- [ ] Map a button to **LEARN MODE**. Check that one press and release changes mode once.
- [ ] Stop the host transport, then reload the saved session. No held notes should restart.

---

[Mozaic manual](https://ruismaker.com/manuals/mozaic.pdf) · [Stable guide](https://github.com/Marcos-A/drone-keys/blob/main/README.md)
