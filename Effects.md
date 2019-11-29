Here is a table of all available effects. This table is not final and may change during development.

| Code | Parameters | Continuous? | Applies to | Description                     | CH1 | CH2 | CH3 | CH4 |
|:----:|:----------:|:-----------:|:----------:|:-------------------------------:|:---:|:---:|:---:|:---:|
| 0xy  | 2          | Yes         | Track      | Arpeggio with halftones x and y |  ✓  |  ✓ |  ✓  |     |
| 1xx  | 1          | Yes         | Track      | Pitch slide up                  |  ✓  |  ✓ |  ✓  |     |
| 2xx  | 1          | Yes         | Track      | Pitch slide down                |  ✓  |  ✓ |  ✓  |     |
| 3xx  | 1          | Yes         | Track      | Automatic portamento            |  ✓  |  ✓ |  ✓  |     |
| 4xx  | 2          | Yes         | Track      | Vibrato                         |  ✓  |  ✓ |  ✓  |     |
| 7xy  | 2          | Yes         | Track      | Tremolo                         |  ✓  |  ✓ |     |  ✓  |
| Axy  | 2          | Yes         | Track      | Volume slide                    |  ✓  |  ✓ |     |  ✓  |
| Bxx  | 1          | No          | Pattern    | Pattern goto                    |  ✓  |  ✓ |  ✓  |  ✓  |
| C00  | 0          | No          | Pattern    | Pattern halt                    |  ✓  |  ✓ |  ✓  |  ✓  |
| Fxx  | 1          | No          | Pattern    | speed/tempo change              |  ✓  |  ✓ |  ✓  |  ✓  |
| Gxx  | 1          | No          | Track      | Note delay                      |  ✓  |  ✓ |  ✓  |  ✓  |
| Pxx  | 1          | No          | Track      | Fine tuning                     |  ✓  |  ✓ |  ✓  |     |
| Qxy  | 2          | Yes         | Track      | Note slide up                   |  ✓  |  ✓ |  ✓  |     |
| Rxy  | 2          | Yes         | Track      | Note slide down                 |  ✓  |  ✓ |  ✓  |     |
| Sxx  | 1          | No          | Track      | Note delay (muted)              |  ✓  |  ✓ |  ✓  |  ✓  |

### Notes

Effects that modify the hardware such as sweep, envelope, duty are not going to be implemented. Instruments have complete access to the hardware so you should use those instead when tracking.

The effects chosen are a reduced set from famitracker's, with the same syntax for convenience.

When more than one effect that applies to the pattern appears on one row, the last one found (from track 1 to 4) is used. For example if F22 is on track 1 and F30 is on track 2, then F30 will be applied.

Continuous effects can be turned off by setting the same effect with one parameter set to 0.