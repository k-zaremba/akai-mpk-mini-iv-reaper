# Akai MPK mini IV — REAPER control via ReaLearn (dual-instance)

## Introduction

This is an early-version attempt at a full control configuration for the **Akai MPK
mini IV** in **REAPER**, using **only ReaLearn (Helgobox) and vanilla REAPER
actions**. Feel free to take an inspiration and extend it on you own. I do not have any prior experience in translating controllers in ReaLearn so there's that.

Because the MPK mini IV has no official REAPER script, everything here is
reverse-engineered from the device's MIDI output and wired up by hand in ReaLearn.

## The idea

Run **two ReaLearn instances**, split by MIDI port, so the same controller can both
**steer REAPER** and **play instruments** without the two roles fighting:

- **Control instance** (reads the MPK *DAW* port): pads = mixer (mute/solo/arm),
  transport, SHIFT layer.
- **Play/knobs instance** (reads *all* MIDI inputs): knobs = FX control, track
  navigation, FX-window control, SHIFT layer.

You flip the hardware between a **DAW preset** (control) and a **USER preset**
(playing) with the on-board PLUGIN/DAW button; MIDI-channel separation keeps the two
contexts from colliding.

## How to set up

### Hardware setup

1. Update the MPK mini IV firmware (Akai's site) before starting.
2. **DAW preset** — leave default (keys/knobs = ch1, pads = ch10). This is your
   **Control** mode.
3. **USER preset** — this is your **Play** mode. Open the Global Menu
   (hold **SHIFT + LOOP**) and set:
   - **MidiCh = 2** (moves the keys to ch2)
   - **PadCh = 11** (moves the pads to ch11)
   - **KnobM = Rel** (relative knobs)
4. In REAPER **Settings → MIDI Inputs**, enable both "Akai Professional - MPK mini IV - DAW Port" and
   "Akai Professional - MPK mini IV - MIDI Port" ports as inputs.

### ReaLearn setup

Two instances:

- **Control instance** — add ReaLearn to the **Monitoring FX** chain
  (View → Monitoring FX). Set its **Input = MPK mini IV DAW port**. Load preset
  **`mpk-mini-iv-dawport.json`**.
- **Play/knobs instance** — add a normal track (e.g. "MPK Control"); set its input
  to **All MIDI Inputs / All Channels**, **record-arm it and enable input
  monitoring**. Add ReaLearn on that track with **Input = `<FX Input>`**. Load
  preset **`mpk-mini-iv-allports.json`**.

> Why two: in the DAW preset the pads are emitted on *both* ports, so the pad
> (mute/solo) instance must read a **single** port to avoid double-triggering. The
> knobs/nav instance reads everything (and sees SHIFT, which lives on the DAW port).

For playing instruments, set your instrument track input to **MIDI ch2** (keys) and
a drum track to **MIDI ch11** (pads in USER preset).

## How to use

- **Control instance** handles the mixer-style controls and transport. Use it mostly
  in the **DAW preset**.
- **Play/knobs instance** handles knobs (FX), track navigation and the FX window.
  It's active in both presets; in the **USER preset** you also play keys (ch2) and
  drums (pads, ch11).
- **SHIFT** = the on-board SHIFT button; hold it for the secondary function of a
  control. Double-tapping SHIFT latches it on (hands-free layer).

### Mappings

| Control | Instance | Base | SHIFT held |
|---------|----------|------|------------|
| Knobs 1–8 | Play | FX param 1–8 of focused FX (selected track) | Volume of tracks 1–8 |
| Pads Bank A, tap | Control | Mute tracks 1–8 | — |
| Pads Bank A, double-tap | Control | Solo tracks 1–8 | — |
| Pads Bank B, tap | Control | Arm tracks 1–8 | — |
| Encoder (turn) | Play | Nudge last-touched parameter | Browse/scroll the track's FX chain |
| Minus / Plus | Play | Previous / next track | — |
| Pad 1 + SHIFT (CC32) | Play | Toggle FX chain window of selected track | — |
| Undo | Control | Undo | Redo |
| Loop | Control | Toggle repeat | — |
| Stop/Play | Control | Play/Stop | Play/Pause |
| Record | Control | Record | — |
| Overdub | Control | — (free) | Toggle global automation override |
| Tap Tempo | Control | — (free) | Toggle metronome |
| Keyboard | — | Plays instruments (ch1 in DAW preset, ch2 in USER preset) | — |

Pads switch between Bank A and Bank B with the on-board **Bank A/B** button.

## Unused / not-yet-assigned

- **Pads Bank B, double-tap**
- **Overdub** (base), **Tap Tempo** (base)
- **Encoder press**, **SHIFT + Minus/Plus**
- **Bank A/B button** as a mappable control
- **Keyboard keys in DAW/Control mode** (ch1) — the whole keybed is unused there and
  could trigger actions/markers
- **USER-preset pad CC# / Program-Change modes** — extra control pages
- ...and probably many more.

## Notes / limitations

- SHIFT + Loop, SHIFT + pads, and the ARP/Latch/Note-Repeat buttons are changing hardware modes so they are not mapped
