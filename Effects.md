Here is a table of all available effects. This table is not final and may change during development.

| Code | Parameters | Continuous? | Applies to | Description                     | CH1 | CH2 | CH3 | CH4 |
|:----:|:----------:|:-----------:|:----------:|:-------------------------------:|:---:|:---:|:---:|:---:|
| 0xy  | 2          | Yes         | Track      | Arpeggio with halftones x and y |  ✓  |  ✓ |  ✓  |     |
| 1xx  | 1          | Yes         | Track      | Pitch slide up                  |  ✓  |  ✓ |  ✓  |     |
| 2xx  | 1          | Yes         | Track      | Pitch slide down                |  ✓  |  ✓ |  ✓  |     |
| 3xx  | 1          | Yes         | Track      | Automatic portamento            |  ✓  |  ✓ |  ✓  |     |
| 4xx  | 2          | Yes         | Track      | Vibrato                         |  ✓  |  ✓ |  ✓  |     |
| Bxx  | 1          | No          | Pattern    | Pattern goto                    |  ✓  |  ✓ |  ✓  |  ✓  |
| C00  | 0          | No          | Pattern    | Pattern halt                    |  ✓  |  ✓ |  ✓  |  ✓  |
| D00  | 0          | No          | Pattern    | Pattern skip                    |  ✓  |  ✓ |  ✓  |  ✓  |
| Exx  | 1          | No          | Track      | Set envelope register           |  ✓  |  ✓ |     |  ✓  |
| Fxx  | 1          | No          | Pattern    | speed/tempo change              |  ✓  |  ✓ |  ✓  |  ✓  |
| Gxx  | 1          | No          | Track      | Note delay                      |  ✓  |  ✓ |  ✓  |  ✓  |
| Hxx  | 1          | No          | Track      | Set hardware sweep register     |  ✓  |     |     |     |
| Pxx  | 1          | No          | Track      | Fine tuning                     |  ✓  |  ✓ |  ✓  |     |
| Qxy  | 2          | Yes         | Track      | Note slide up                   |  ✓  |  ✓ |  ✓  |     |
| Rxy  | 2          | Yes         | Track      | Note slide down                 |  ✓  |  ✓ |  ✓  |     |
| Sxx  | 1          | No          | Track      | Note delay (muted)              |  ✓  |  ✓ |  ✓  |  ✓  |
| Vxx  | 1          | No          | Track      | Set Duty/Wave volume/noise      |  ✓  |  ✓ |  ✓  |  ✓  |


Effects to be implemented in the future
| Code | Parameters | Continuous? | Applies to | Description                     | CH1 | CH2 | CH3 | CH4 |
|:----:|:----------:|:-----------:|:----------:|:-------------------------------:|:---:|:---:|:---:|:---:|
| 7xy  | 2          | Yes         | Track      | Tremolo                         |  ✓  |  ✓ |     |  ✓  |
| Axy  | 2          | Yes         | Track      | Volume slide                    |  ✓  |  ✓ |     |  ✓  |

### Notes

Volume effects are not implemented at this time since changing the volume on the gameboy requires
a channel retrigger, which resets the phase. Software volume control (without retrigger) is doable but tricky. 
This may change in the future.

The effects chosen are a reduced set from famitracker's, with the same syntax for convenience.

When more than one effect that applies to the pattern appears on one row, the last one found (from track 1 to 4) is used. For example if F22 is on track 1 and F30 is on track 2, then F30 will be applied.

Continuous effects can be turned off by setting the same effect with one parameter set to 0.