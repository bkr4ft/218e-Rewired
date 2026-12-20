# Rhythm edit mode

Option cell 28, `rhythm_mode`, live byte `0x6d34`. A Keen Model 220 style
pattern editor: the arpeggiator's rhythm is drawn on the keys instead of in
the builder page's grid, and is independent of the notes held.

Status (stage 3, branch `rhythm-chain`): steps, length and slot (stage 1);
Euclidean hits, turning the pattern with pads 1 and 4 and the strip, pads
that act on the tap, and the hit lamp (stage 2); chains of slots and pad 3's
copy (stage 3). Key 27 (span) is still reserved. Everything below is tested in emulation; nothing yet on an
instrument.

## Playing it

| Control | In rhythm edit mode |
|---|---|
| Pads 1 + 3, held about a second | Enter; the same hold again leaves. Not in edit mode, not while the sequencer records, and only with the arp switch on (latch is the useful position: your hands are on the keys) |
| Keys 1-16 | Toggle that step of the slot being edited. An unused slot becomes 16 silent steps on the first touch. A step drawn by hand makes the slot a drawn pattern |
| Key 25 held + key 1-24 | Length of the slot, 1-24 steps. A Euclidean slot spreads its hits again over the new length, turned as far as they were, with as many hits as still fit; a drawn slot keeps its steps |
| Key 26 held + key 1-24 | Hits: that many hits (at most the length) spread as evenly as they go over the length, the first on step 1. The slot is Euclidean from then on |
| Key 28 held + key 1-16 | Chain: that many slots play one after another from this one, itself first, each for its own length, then round again. 1 is no chain. At most 16, and never past slot 32 |
| Key 29 held + key 1-24 | Slot to edit, 1-24. Its chain starts, from this slot, when the pattern playing wraps |
| Key 27 | Reserved: span (polyrhythm) |
| Pad 1, tapped | Turn the pattern one step earlier: step 1 goes round to the last step |
| Pad 4, tapped | Turn the pattern one step later |
| Pad 2, tapped | Clear the slot being edited: no steps, its length kept |
| Pad 3, tapped | Copy the slot being edited into the next slot - steps, length, Euclidean bit, chain - and edit that one. Up to slot 24 |
| Strip, dragged | Turn the pattern one step per sixteenth of the strip's travel, later to the right, earlier to the left |
| Lights | Pads 1 and 3 blink while the mode is on; the strip's pulse lamp flashes on every hit |

The pads act when they are let go, and only alone: a pad's tap is read when
no pad is held any more, and two pads held together at any point of the
touch do nothing. So pads 2 + 3 (the latch's state chord) and pads 1 + 4 do
nothing in the mode, and neither the latch's pads 2 + 3 hold nor the
sequencer's pad 4 hold can count while the mode is on. The pads 1 + 3 chord
that leaves is not a tap either.

A turn works inside the slot's length; steps past the length stay where
they are. An unused slot does not turn.

A chain plays with the mode on or off: it is what the gate does whenever the
option is on. Each member plays its own length; an unused member plays one
open step and hands on, as an unused slot always did. Changing slot with key
29 waits for the pattern playing to finish, then plays the new slot's chain
from its first member; key 29 on the slot whose chain is playing changes
nothing. Pad 3 makes a chain quick to fill: copy, change the copy, copy
again, then chain the first slot over as many as you made. A slot past 24
has no chain (it is 1).

The hits are spread by the even-spacing rule: step i (counting from 0)
sounds when `(i * hits) mod length < hits`. That is Bjorklund's pattern or
one of its turns, with the first hit on step 1: three over eight is
`x..x..x.`, three over sixteen `x.....x....x....`, five over eight
`x.x.xx.x` (Bjorklund's `x.xx.xx.` turned).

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

## What a slot keeps

The mask and the length are the settings record's pattern bank
(`0x69a8` and `0x6a28` in the mirror, docs/SETTINGS.md). What the editor
adds rides in the record's two reserved runs, which a commit now writes as
they stand in staging instead of as zeros:

| Record | Staged at | What |
|---|---|---|
| `0x288..0x2a7` | `0x6d08 + slot` | one byte a slot: bit 7 set while the slot is Euclidean; bits 0..6 zero (kept for later stages) |
| `0x014..0x01f` | `0x6a94..0x6a9f` | the chains of slots 1-24, chain - 1 in a nibble each: slot n's in byte n / 2, the low nibble for an even n (counting from 0) |

The number of hits is not stored: it is the steps the slot has. Neither is
the turn: when the length changes, the turn is found again as the smallest
one that makes the hits spread over the old length match the mask. A
pattern that repeats inside its length (four hits over sixteen) has several
turns that give the same mask, and the smallest is the one kept.

`settings_defaults` (boot, and NRPN `0x3f02`) zeroes both runs;
`rhythm_load`, in `settings_reload`'s copy, fills them from the record it
loads (boot, and `0x3f01`). Nothing on the wire reads or writes them: no
NRPN, no dump entry, so the builder page neither sees nor sends them. A
page send replaces masks and lengths but leaves each slot's byte, and a
Euclidean bit over a mask that is no turn of evenly spread hits is read as
a drawn slot (the next length change keeps the steps and clears the bit).

## Where it lives

| Block | Address | What |
|---|---|---|
| `rhythm_boot` | `0x80024600` | seq_restart_init's pool word: zeroes RAM `0x6d60..0x6d7f`, then seq_restart_clear |
| `rhythm_select` | `0x80024620` | `arpSelector`: the rhythm gate with the option on, else knob_selector_dispatch |
| `rhythm_lib` | `0x80024640` | leaves on a slot's mask: low-bits mask, get, put, count, even spread, turn later, turn earlier |
| `rhythm_key` | `0x80024700` | the note-on pool word `0x80005e8c`: presses go to rhythm_edit in the mode, then back to the press handler's return at `0x80005e80`, past its first-key arp step |
| `rhythm_edit` | `0x80024740` | which parameter key is held, from the touch flags at state+0x239; then rhythm_act |
| `rhythm_scan` | `0x80024860` | scan_housekeeping's pool word: pad_octave_scan, then the pads 1 + 3 hold, the freeze, rhythm_pads and the lights |
| `rhythm_gate` | `0x80024a80` | arp_pattern_gate's rule on the playing slot, step cell `0x6150`; a hit in the mode starts the lamp |
| `rhythm_act` | `0x80024b80` | one key's edit: step, length (spreading a Euclidean slot again), hits, slot |
| `rhythm_pads` | `0x80024d80` | per scan in the mode: the taps, the strip drag, the lamp; holds the latch's and the sequencer's hold counts at zero |
| `rhythm_rot` | `0x80024f10` | turns the slot being edited one step either way |
| `rhythm_load` | `0x80024fa0` | settings_reload's pool word: settings_copy_top, then the reserved runs out of the record |
| `rhythm_chain` | `0x80024fe0` | a slot's chain, get and set; the next slot at a wrap; pad 3's copy |

RAM `0x6d60`, zeroed at every boot: +0 mode, +1 hold fired, +2 hold count
(halfword), +4 slot edited, +5 slot playing, +6 frozen pad, +7 pad standing
with no pad held, +8 pad 2's last level, +9 bank changed, +0xa the pads held
since none was (bits, pad 1 = 1), +0xb the strip is being dragged, +0xc
where the drag last turned the pattern (halfword, strip units), +0xe the hit
lamp's countdown (8 scans, 40 ms), +0xf the chain member playing, counted
from its head, +0x10 the head, the slot whose chain is playing.

The hit lamp is LED channel 7, the strip's pulse lamp (the factory lights it
for the strip's pulse and blinks it in strip calibration). While the strip
is touched the lamp is left to the strip.

## What checks it

In emulation (`tools/test_controls.py`): `rhythmUnused`, `rhythmEntry`,
`rhythmKeys`, `rhythmEdits` and `rhythmEuclid` under the `rhythm` and
`default` configurations, and `rhythmOff` under `patterns`, which has the
option off. `rhythmEuclid` covers hits, spreading again on a new length
with the turn kept, pads 1 and 4 on the lift, the strip drag a sixteenth at
a time in both directions, a drawn step clearing the Euclidean bit, pad 2 on
the lift, pads 2 + 3 and 1 + 4 doing nothing (the latch state unchanged),
pad 4 held not counting the sequencer's hold, an unused slot not turning,
and the lamp's countdown in and out of the mode. `rhythmChain` covers a
chain of three playing in turn each at its own length, key 29 mid-pattern
waiting for the wrap and starting the new chain from its head, the limits
(16, slot 32, none from 25), an unused member, and pad 3's copy on the lift
up to slot 24. `SettingsRegression`
(`tools/test_persistence.py`) commits the reserved runs, power-cycles,
and checks `0x3f01` and `0x3f02` (`rhythmKeeps`), and that rhythm_boot
zeroes its 32 bytes. `0x80005b6a` sets the touch flag at state+0x239 and
counts it at state+0x238 before it calls the note-on through `0x80005e8c`,
so a swallowed press still reads as held; on the lift `0x80005a50` leaves a
key whose note flag is clear alone.

Not covered: the lamps themselves (only the countdown and the calls), the
capacitive pads and the strip's real positions, and timing on the
instrument.
