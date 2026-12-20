# Rhythm edit mode

Option cell 28, `rhythm_mode`, live byte `0x6d34`. Stage 1 of a Keen
Model 220 style pattern entry: the arpeggiator's rhythm is drawn on the keys
instead of in the builder page's grid, and is independent of the notes held.

## Playing it

| Control | In rhythm edit mode |
|---|---|
| Pads 1 + 3, held about a second | Enter; the same hold again leaves. Not in edit mode, not while the sequencer records, and only with the arp switch on (latch is the useful position: your hands are on the keys) |
| Keys 1-16 | Toggle that step of the slot being edited. An unused slot becomes 16 silent steps on the first touch |
| Key 25 held + key 1-24 | Length of the slot, 1-24 steps |
| Key 29 held + key 1-24 | Slot to edit, 1-24. It starts playing when the playing pattern wraps |
| Keys 26-28 | Reserved: hits (Euclidean), span (polyrhythm), chain |
| Pad 2 | Clear the slot being edited |
| Lights | Pads 1 and 3 blink while the mode is on |

While the mode is on the keys play nothing, the pads' octave or preset
selection is frozen at the one standing before the chord, and the pad
octave double taps cannot fire. Leaving commits the settings record when the
bank changed, so the patterns survive a power cycle.

With the option on, the slot playing gates the arp whatever knob 2 does, so
knob 2 is free for spacing, quantized randomness or swing. A slot of length
0 is unused and lets every step sound. So does a slot of 32 steps with none
set, which is what slot 1 holds in an image built without a pattern bank;
its first edit makes it 16 steps. Any other slot with no steps is a silent
bar, and a 32-step slot emptied by pad 2 or by its last step becomes 16
silent steps. Rests do not advance the arp's note order, as with knob 2's
pattern bank. The sequencer's selector goes through the same dispatcher, as
it does for knob 2 on patterns.

## Where it lives

| Block | Address | What |
|---|---|---|
| `rhythm_boot` | `0x80024600` | seq_restart_init's pool word: zeroes RAM `0x6d60..0x6d6f`, then seq_restart_clear |
| `rhythm_select` | `0x80024620` | `arpSelector`: the rhythm gate with the option on, else knob_selector_dispatch |
| `rhythm_gate` | `0x80024640` | arp_pattern_gate's rule on the playing slot, step cell `0x6150` |
| `rhythm_key` | `0x80024700` | the note-on pool word `0x80005e8c`: presses go to rhythm_edit in the mode, then back to the press handler's return at `0x80005e80`, past its first-key arp step |
| `rhythm_edit` | `0x80024740` | steps, length and slot from a press; parameter keys read from the touch flags at state+0x239 |
| `rhythm_scan` | `0x80024860` | scan_housekeeping's pool word: pad_octave_scan, then the pads 1 + 3 hold, pad 2, the freeze and the lights |

RAM `0x6d60`: +0 mode, +1 hold fired, +2 hold count (halfword), +4 slot
edited, +5 slot playing, +6 frozen pad, +7 pad standing with no pad held,
+8 pad 2's last level, +9 bank changed.

## What checks it

`tools/test_controls.py` runs five checks in emulation: `rhythmUnused`,
`rhythmEntry`, `rhythmKeys` and `rhythmEdits` under the `rhythm` and
`default` configurations, and `rhythmOff` under `patterns`, which has the
option off. `0x80005b6a` sets the touch flag at state+0x239 and counts it at
state+0x238 before it calls the note-on through `0x80005e8c`, so a swallowed
press still reads as held; on the lift `0x80005a50` leaves a key whose note
flag is clear alone.

Not covered: the lights, the capacitive pads and timing on the instrument.
