# MPK mini IV — Dual-context (single instance)

Preset file: `mpk-mini-iv-dual.json` · ReaLearn name: **"MPK mini IV (Dual-context)"**

## The idea

One ReaLearn instance, two hardware "contexts" you flip between with the on-board
**PLUGIN/DAW** button:

- **DAW preset = Control mode** — knobs, pads and transport steer REAPER.
- **USER preset = Play mode** — keyboard plays instruments, pads play drums, knobs
  still tweak FX.

The trick that makes it collision-free is **MIDI channel separation**. In the USER
preset you retune the device's channels, so the same physical pad/key sends a
*different* message per context, and ReaLearn (plus your track inputs) can tell
them apart. Knobs and transport stay universal.

## One-time hardware setup

**DAW preset** — leave default (keys/knobs = ch1, pads = ch10).

**USER preset** — open the Global Menu (hold **SHIFT + LOOP**), set:
- **MidiCh = 2** → moves the **keys** to ch2. (Note: knobs stay ch1 — the manual's
  "keys and knobs" is inaccurate; MidiCh only moves the keys.)
- **PadCh = 11** → moves the **pads** to ch11.
- **KnobM = Rel** → relative knobs (same feel as DAW preset).
Exit with the PLUGIN/DAW button.

## REAPER / ReaLearn setup

1. Put **one** ReaLearn instance on the **Monitoring FX** chain (View → Monitoring
   FX) so it's global.
2. Set its **input to receive all MPK ports** (e.g. ReaLearn input = `<FX input>`
   on a track whose input is "All MIDI Inputs", or otherwise route both the MPK
   **DAW** and **MIDI** ports in). Both ports are required: transport/SHIFT/tap
   live on the DAW port, while nav (Minus/Plus/big knob) lives on the MIDI port.
3. Load the **MPK mini IV (Dual-context)** preset in the main compartment.
4. Track routing for Play mode:
   - **Piano/instrument track**: input = MIDI, **channel 2** (USER-preset keys).
   - **Drum track**: input = MIDI, **channel 11** (USER-preset pads).

## Why channels, not ports

| Control | DAW preset | USER preset | Separated by |
|---------|-----------|-------------|--------------|
| Keys    | ch1       | **ch2**     | channel |
| Pads    | ch10      | **ch11**    | channel |
| Knobs   | ch1 (DAW port) | ch1 (MIDI port) | port only — so knobs stay ONE role |
| Transport/SHIFT/Tap | ch1 (DAW port) | ch1 (DAW port) | universal |
| Nav (±, big knob) | MIDI port | MIDI port | universal |

Pads are the only control that must switch role (mute/solo vs drums), and they do
it cleanly by channel: the mute/solo mappings only listen on **ch10**, so USER-preset
pads (**ch11**) pass straight through to your drum track and never trigger mixing.

## ⚠ Known caveat: pad double-trigger in DAW preset

In the **DAW preset**, pad notes (ch10) are emitted on **both** the DAW port and the
MIDI port simultaneously. An instance reading all ports therefore receives each ch10
pad hit **twice**, which cancels a toggle (mute on + mute off = nothing).

**Confirmed in testing:** with this single all-ports instance, **mute/solo via pads
does not work in the DAW preset.** So in the dual setup, treat the pads' mute/solo
role as unavailable (the mappings remain for the two-instance variant / base preset).

To get pad mute/solo back:
- Preferred fix: split into **two instances** (one reading the DAW port for
  transport + ch10 pads, one reading the MIDI port for nav + USER-context). Knobs
  don't duplicate, so this stays clean. Ask and this variant can be generated.
- Or accept it and use pads for mute/solo only via the single port that carries them.

(Keys, knobs, nav, transport do **not** duplicate — this only affects ch10 pads.)

## Control map

Identical control assignments to the base preset:

| Control | MIDI | Base | SHIFT |
|---------|------|------|-------|
| Knobs 1–8 | CC24–31 ch1 (rel) | FX param 1–8 of focused FX | Volume tracks 1–8 |
| Pads Bank A | notes 36–43 ch10 | Mute tracks 1–8 | — |
| Pads Bank B | notes 44–51 ch10 | Solo tracks 1–8 | — |
| Undo | CC73 | Undo | Redo |
| Loop | CC74 | Toggle repeat | — (HW Global menu) |
| Stop/Play | CC76 | Play/Stop | Play/Pause |
| Record | CC77 | Record | — (Quantize, free) |
| Overdub | CC78 | — (free) | Automation (toggle bypass all automation) |
| Tap Tempo | CC82 | — (free, needs SWS) | Toggle metronome |
| Big knob turn | CC14 (rel) | Last-touched param (Pan/FX) | — |
| Minus | CC80 | Previous track | — |
| Plus | CC81 | Next track | — |
| SHIFT | CC17 | Layer modifier | — |

Play mode adds (no ReaLearn mapping, routed to tracks):
- **Keys** → ch2 → instrument track.
- **Pads** → ch11 → drum track (velocity-sensitive).

## Unused / free controls
- **Overdub base** (CC78)
- **SHIFT + Record** (Quantize) — no clean vanilla action
- **Tap Tempo base** (CC82) — needs SWS (no vanilla tap-tempo action)
- **Big knob press** (CC13) — also drives the hardware menu; situational
- **SHIFT + Big knob** — reserved (idea: horizontal scroll/zoom)
- **SHIFT + Minus / SHIFT + Plus**
- **Bank A/B button** (CC12) — hardware bank toggle; not mapped
- **SHIFT + Bank A/B button** (CC12) — could switch virtual banks
- **SHIFT + Pad 1** (CC32 ch1) — only shift-pad combo with no hardware side effect;
  candidate for "toggle FX chain window" (note it aliases CC# bank-A pad 1)
- **USER-preset pad CC# / PROG modes** (CC32–47 on ch1 / PC on ch11) — available for
  extra control if you dedicate a pad mode to it instead of drums

## Per-context free controls (available to map/use)

**DAW preset (Control mode):**
- **Keyboard keys (25, ch1)** — unused. Since you're not playing instruments in
  Control mode, the whole keybed is free to map to REAPER actions, markers, track
  selection, etc. A big untapped bank.
- **Pads (ch10)** — mute/solo is unreliable here (double-fire), so effectively free
  unless you use the two-instance variant.

**USER preset (Play mode):**
- Keys (ch2) = piano, pads (ch11) = drums — in use for playing.
- **Pad CC# / PROG modes** — if you don't need all pads for drums, a pad mode can
  send CC32–47 (ch1) / PC (ch11) for an extra control page.
- Nav (±, big knob) and transport still work here (universal).

## Not mappable (hardware-only)
- **SHIFT + Loop** → opens Global menu, sends nothing
- **SHIFT + Pads** → switches pad mode on the device (and fires CC32–39); Would trigger software when switching hardware modes by shift + Pads
- **ARP / Latch / Note Repeat** buttons → no MIDI, hardware functions only
- Pitch/mod wheels, sustain → performance data on the MIDI port (play instruments)

## Expansion ideas
- Last-touched target currently scoped to Track Pan + FX param; widen
  `includedTargets` (volume, sends…) later.
- USER-preset pad CC# mode (16 CCs) could drive an FX/mixer page in Play mode.
- SHIFT + big knob → horizontal scroll/zoom once a relative-friendly target is chosen.
