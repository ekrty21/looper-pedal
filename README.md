# Guitar Loop Pedal

A guitar looper built from scratch on the Electrosmith Daisy Seed: custom analog front end, C++ firmware, and a Python model used to test the loop logic.

## Spec (v1)
- 2 footswitches. FS1: tap cycles record / play / overdub. FS2: tap = stop, double-tap = undo/redo, hold = clear.
- 2 knobs: loop volume, overdub feedback.
- 2 LEDs: red = record/overdub, green = play.
- Mono, 48 kHz, 24-bit. Max loop length 2.5 min. 9 V DC, center-negative.
- Not in v1: custom PCB, reverse, half-speed, MIDI, stereo, dry analog path.

## Status
Just started. See docs/build-log.md.
