# Effect list

**NOTE: This page is no longer being updated, see the [manual page](https://www.trackerboy.org/manual/tracker/effect-list/) instead.**

Here is a table of all available effects. Please note that this table is not final and may change during
development. There are two kinds of effects, track effects and pattern effects.

## Track Effects

These effects are applied to a single track/channel. A continuous effect will run until it is turned off.
Some effects cannot be applied simultaneously (ie, arpeggio and pitch slide). The last set effect takes
priority when in conflict, for example setting pitch slide when arpeggio is enabled will turn off arpeggio.

| Code | Parameters | Continuous? | Description                     |
|:----:|:----------:|:-----------:|:-------------------------------:|
| 0xy  | 2          | Yes         | Arpeggio with halftones x and y |
| 1xx  | 1          | Yes         | Pitch slide up                  |
| 2xx  | 1          | Yes         | Pitch slide down                |
| 3xx  | 1          | Yes         | Automatic portamento            |
| 4xy  | 2          | Yes         | Square vibrato                  |
| 5xx  | 1          | No          | Set vibrato delay               |
| Exx  | 1          | No          | Set channel envelope            |
| Gxx  | 1          | No          | Note delay                      |
| Hxx  | 1          | No          | Set hardware sweep register     |
| I0x  | 1          | No          | Set persistent panning setting  |
| L00  | 0          | No          | Lock channel (music priority)   |
| Pxx  | 1          | No          | Fine tuning                     |
| Qxy  | 2          | Yes         | Note slide up                   |
| Rxy  | 2          | Yes         | Note slide down                 |
| Sxx  | 1          | No          | Delayed note cut                |
| V0x  | 1          | No          | Set channel timbre setting      |

## Pattern effects

These effects apply to the pattern

| Code | Parameters | Description                             |
|:----:|:----------:|:---------------------------------------:|
| Bxx  | 1          | Goto pattern xx in order                |
| C00  | 0          | Pattern halt                            |
| Dxx  | 1          | Goto next pattern and start at row xx   |
| Fxx  | 1          | speed/tempo change (xx is Q4.4 format)  |
| Jxy  | 2          | Set global volume scale                 |
| Txx  | 1          | Play sound effect xx                    |

### Notes

The Exx effect for CH3 sets the waveform with xx being the waveform id.

The set channel timbre effect (V0x), modifies a setting specific to the channel it is used on.
For pulse channels the effect changes the duty (0 = 12.5%, 1 = 25%, 2 = 50% and 3 = 75%). For the wave channel, it sets
the volume (0 = mute, 1 = 25%, 2 = 50%, 3 = 100%). For the noise channel, it sets the width of the
LFSR (0 = 15-bit, 1 2 or 3 = 7-bit). The default timbre settings for the pulse, wave and noise channels
are 75% duty, 100% wave volume, and 15-bit width, respectively. 

I0x changes the channel's panning, where x is a value from 0 to 3 (0 = mute, 1 = left, 2 = right, 3 = middle).

Hxx can only be used on CH1 (Only CH1 has a frequency sweep).

Frequency effects on CH4 modulate note values for all effects. For example, pitch slides transpose the
current note by the parameter given. A note slide up with parameter 1 will cause the current noise note
to increment by 1 each frame.

The sound effect commands, Txx and L00, are not currently implemented. These may
be implemented in the future if sound effect support is added. The Txx effect starts
playing a sound effect. Sound effects are prioritized over music so music will
stop updating on the channels the sound effect requires. The sound effect "unlocks"
its channels and then locks them when finished. The L00 effect manually locks the
channel, or gives priority to music.

Volume effects are not implemented at this time since changing the volume on the gameboy requires
a channel retrigger, which resets frequency counter. Software volume control (without retrigger) is doable but tricky.
Hardware envelope will be used in the mean time as it is easier to implement and has little overhead.
This may change in the future.

The effects chosen are a reduced set from FamiTracker's, with the same syntax for convenience.

Sound effects are prioritized over music. When a sound effect is triggered, all tracks it uses will be
unlocked. This means that any notes on those track(s) will be ignored while the sound effect plays. The track
is locked when the sound effect finishes playing or by using the L00 effect.

Continuous effects can be turned off by setting the same effect with one parameter set to 0.

The Jxy effect (global volume) effects both music and SFX.
