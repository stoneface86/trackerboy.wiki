**NOTE: This page is no longer being updated, see the [manual page](https://www.trackerboy.org/manual/tracker/speed/) instead.**

Tempo, RPB and Speed determine the timing of a trackerboy song.

# Definitions

* tempo: pace of the song, measured in bpm
* RPB: stands for rows per beat. This determines how many rows make up a beat
* speed: This value determines how long a row runs, measured in frames/row

# Calculation

`speed = (60 fps * 60 sec/min) / (tempo * RPB)`  
`speed = 3600 f/min / (tempo * RPB)`

The speed is in Q4.4 format so the result should be rounded to the nearest sixteenth.

The actual tempo can then be calculated by using the rounded speed

`tempo = 3600 f/min / (speed * RPB)`

## Example calculations

Tempo = 170, RPB = 8  
`speed = 3600 / (170 * 8) = 2.657 = 2.625`  
In this case the tempo was set to 170, but the actual tempo used by the tracker is  
`tempo = 3600 / (2.625 * 8) = 171.428`  
Be careful with your settings! Not all tempo and RPB pairs can be used by the tracker due to loss of precision.

Tempo = 150, RPB = 8  
`speed = 3600 / (150 * 8) = 3`

Tempo = 150, RPB = 4  
`speed = 3600 / (150 * 4) = 6`

In the two examples above, the speed was not rounded so the actual tempo matches the desired tempo. Try to use pairs such as these.

# Speed format

The speed refers to how many frames each row gets. Fixed-point representation (Q format) is used for the speed. 4 bits are used for the integral and 4 bits are used for the fraction (Q4.4). All possible values for speed exist in the range 0.0-15.9375 Valid speed values are in the range 1.0-15.0. The fractional part of the speed accumulates until a whole frame is made.

If a speed has no fractional part, then EVERY row will take the same amount of frames to run.  
If a speed has a fractional part, then SOME rows will take an extra frame than others.

## Example timings

Speed = 2.0:   `2 2 2 2 2 2 2 2 2 ...`  
Speed = 2.5:   `2 3 2 3 2 3 2 3 2 ...`  
Speed = 2.75:  `2 3 3 3 2 3 3 3 2 ...`  
Speed = 2.125: `2 2 2 2 2 2 2 3 2 ...`
