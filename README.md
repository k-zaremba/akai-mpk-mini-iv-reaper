# Akai MPK mini IV — REAPER control via ReaLearn (dual-instance)

## Introduction

This is an early-version attempt at a full control configuration for the **Akai MPK
mini IV** in **REAPER**, using **only ReaLearn (Helgobox) and vanilla REAPER
actions**. Feel free to take an inspiration and extend it on your own. I do not have
any prior experience in translating controllers in ReaLearn so there's that.

Because the MPK mini IV has no official REAPER script, everything here is
reverse-engineered from the device's MIDI output and wired up by hand in ReaLearn.

## The idea

Run **two ReaLearn instances**, split by MIDI port, so the same controller can both
**steer REAPER** and **play instruments** without the two roles fighting:

- **Control instance** (reads the MPK *DAW* port): pads = mixer (mute/solo/arm),
  transport, SHIFT layer, DAW-context knobs (volume/pan).
- **Play instance** (reads *all* MIDI inputs): knobs = FX control with banks,
  track navigation, FX-window control, SHIFT layer.

You flip the hardware between a **DAW preset** (control) and a **USER preset**
(playing) with the on-board PLUGIN/DAW button. **Active-preset detection** via SysEx
automatically switches the knob context so the same 8 knobs do different things in
each mode — no manual switching needed.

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
4. In REAPER **Settings → MIDI Inputs**, enable both "Akai Professional - MPK mini IV -
   DAW Port" and "Akai Professional - MPK mini IV - MIDI Port" as inputs.

### ReaLearn setup

Two instances:

- **Control instance** — add ReaLearn to the **Monitoring FX** chain
  (View → Monitoring FX). Set its **Input = MPK mini IV DAW port**. Load preset
  **`mpk-mini-iv-dawport.json`**.
- **Play instance** — add a normal track (e.g. "MPK Control"); set its input
  to **All MIDI Inputs / All Channels**, **record-arm it and enable input
  monitoring**. Add ReaLearn on that track with **Input = `<FX Input>`**. Load
  preset **`mpk-mini-iv-allports.json`**.

> Why two: in the DAW preset the pads are emitted on *both* ports, so the pad
> (mute/solo) instance must read a **single** port to avoid double-triggering. The
> knobs/nav instance reads everything (and sees SHIFT, which lives on the DAW port).

For playing instruments, set your instrument track input to **MIDI ch2** (keys) and
a drum track to **MIDI ch11** (pads in USER preset).

## How to use

- **Control instance** handles pads, transport and knobs in DAW/Control mode.
- **Play instance** handles knobs in USER/Play mode, track navigation and the
  FX window. In USER preset, keys (ch2) play instruments and pads (ch11) can play drums.
- **SHIFT** = the on-board SHIFT button; hold it for secondary functions. Double-tap
  SHIFT latches the layer on hands-free.
- When you switch hardware presets with the PLUGIN/DAW button, the device sends a
  SysEx message that the presets detect — knob context switches automatically.

### Mappings

| Control | Instance | Context | Base | SHIFT held |
|---------|----------|---------|------|------------|
| Knobs 1–8 | Play | USER preset, bank 1 | FX params 1–8 of focused FX | Volume tracks 1–8 |
| Knobs 1–8 | Play | USER preset, bank 2 | FX params 9–16 of focused FX | Volume tracks 1–8 |
| Knobs 1–8 | Control | DAW preset | Volume tracks 1–8 | Pan tracks 1–8 |
| SHIFT + Plus | Play | — | Switch to bank 2 | — |
| SHIFT + Minus | Play | — | Switch to bank 1 | — |
| Pads Bank A, tap | Control | — | Mute tracks 1–8 | — |
| Pads Bank A, double-tap | Control | — | Solo tracks 1–8 | — |
| Pads Bank B, tap | Control | — | Arm tracks 1–8 | — |
| Encoder (turn) | Play | — | Nudge last-touched parameter (Pan/FX) | Browse FX chain |
| Minus / Plus | Play | — | Previous / next track | — |
| SHIFT + Pad 1 (CC32) | Play | — | Toggle FX chain window of selected track | — |
| Undo | Control | — | Undo | Redo |
| Loop | Control | — | Toggle repeat | — |
| Stop/Play | Control | — | Play/Stop | Play/Pause |
| Record | Control | — | Record | — |
| Overdub | Control | — | — (free) | Toggle global automation override |
| Tap Tempo | Control | — | — (free) | Toggle metronome |
| Keyboard | — | DAW preset | Plays instruments on ch1 | — |
| Keyboard | — | USER preset | Plays instruments on ch2 | — |

Pads switch between Bank A and Bank B with the on-board **Bank A/B** button.

## Unused / not-yet-assigned

- **Pads Bank B, double-tap**
- **Overdub** (base), **Tap Tempo** (base)
- **Encoder press**
- **Bank A/B button** as a mappable control
- **Keyboard keys in DAW/Control mode** (ch1) — the whole keybed is unused there and
  could trigger actions, markers, etc.
- **USER-preset pad CC# / Program-Change modes** — extra control pages
- more knob banks in both layers
- ...and probably many more.

## Notes / limitations

- SHIFT + Loop, SHIFT + pads, and the ARP/Latch/Note-Repeat buttons change hardware
  modes and are not mapped.
