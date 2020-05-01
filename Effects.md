# Effect list

Here is a table of all available effects. Please note that this table is not final and may change during
development. There are two kinds of effects, track effects and pattern effects. A track effect is set in
a track's effect column and the effect will apply to that track only. If the track does not support the
effect it is ignored by the tracker. Pattern effects are set in the pattern effect column and can only
be used in that column. Attempting to use a pattern effect in a track effect column and vice versa will
be ignored by the tracker.

## Track Effects

These effects are applied to a single track/channel. A continuous effect will run until it is turned off.
Some effects cannot be applied simultaneously (ie, arpeggio and pitch slide). The last set effect takes
priority when in conflict, for example setting pitch slide when arpeggio is enabled will turn off arpeggio.

| Code | Parameters | Continuous? | Description                     | CH1 | CH2 | CH3 | CH4 |
|:----:|:----------:|:-----------:|:-------------------------------:|:---:|:---:|:---:|:---:|
| 0xy  | 2          | Yes         | Arpeggio with halftones x and y |  ✓  |  ✓ |  ✓  |     |
| 1xx  | 1          | Yes         | Pitch slide up                  |  ✓  |  ✓ |  ✓  |     |
| 2xx  | 1          | Yes         | Pitch slide down                |  ✓  |  ✓ |  ✓  |     |
| 3xx  | 1          | Yes         | Automatic portamento            |  ✓  |  ✓ |  ✓  |     |
| 4xy  | 2          | Yes         | Vibrato                         |  ✓  |  ✓ |  ✓  |     |
| Exx  | 1          | No          | Set persistent volume setting   |  ✓  |  ✓ |  ✓  |  ✓  |
| Gxx  | 1          | No          | Note delay                      |  ✓  |  ✓ |  ✓  |  ✓  |
| Hxx  | 1          | No          | Set hardware sweep register     |  ✓  |     |     |     |
| Jxy  | 2          | No          | Set persistent panning setting  |  ✓  |  ✓ |  ✓  |  ✓  |
| Mxx  | 1          | Yes         | Run the given macro             |  ✓  |  ✓ |  ✓  |  ✓  |
| N00  | 0          | No          | Stop running the macro          |  ✓  |  ✓ |  ✓  |  ✓  |
| Pxx  | 1          | No          | Fine tuning                     |  ✓  |  ✓ |  ✓  |     |
| Qxy  | 2          | Yes         | Note slide up                   |  ✓  |  ✓ |  ✓  |     |
| Rxy  | 2          | Yes         | Note slide down                 |  ✓  |  ✓ |  ✓  |     |
| Sxx  | 1          | No          | Delayed note cut                |  ✓  |  ✓ |  ✓  |  ✓  |
| Vxx  | 1          | No          | Set persistent timbre setting   |  ✓  |  ✓ |  ✓  |  ✓  |

## Pattern effects

These effects apply to the pattern

| Code | Parameters | Description                             |
|:----:|:----------:|:---------------------------------------:|
| Bxx  | 1          | Goto pattern xx in order                |
| C00  | 0          | Pattern halt                            |
| Dxx  | 1          | Goto next pattern and start at row xx   |
| Fxx  | 1          | speed/tempo change (xx is Q5.3 format)  |
| Sxx  | 1          | Play sound effect xx                    |
| T0x  | 1          | Stop playing sound effect on x channels |

Effects to be (possibly) implemented in the future
| Code | Parameters | Continuous? | Applies to | Description                     | CH1 | CH2 | CH3 | CH4 |
|:----:|:----------:|:-----------:|:----------:|:-------------------------------:|:---:|:---:|:---:|:---:|
| 7xy  | 2          | Yes         | Track      | Tremolo                         |  ✓  |  ✓ |     |  ✓  |
| Axy  | 2          | Yes         | Track      | Volume slide                    |  ✓  |  ✓ |     |  ✓  |

### Notes

Volume effects are not implemented at this time since changing the volume on the gameboy requires
a channel retrigger, which resets the phase. Software volume control (without retrigger) is doable but tricky.
Hardware envelope will be used in the mean time as it is easier to implement and has little overhead.
This may change in the future.

The effects chosen are a reduced set from famitracker's, with the same syntax for convenience.

Sound effects are prioritized over music. When a sound effect is triggered, all tracks it uses will be
locked. This means that any notes on those track(s) will be ignored while the sound effect plays. The track
is unlocked when the sound effect finishes playing or by using the T0x effect.

The N00 effect is only necessary when cutting a macro. Macros will run to completion and reset on note trigger.
Setting a macro when one is already running will cut the old one. The new one will get applied on the next note
trigger.

Continuous effects can be turned off by setting the same effect with one parameter set to 0.