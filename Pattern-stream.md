NOTE: This format is not used in the driver or anywhere in the trackerboy source code. It is kept for archival purposes.

# Overview

Pattern streams are pattern data that is understood by the gameboy player. It differs than the format used in libtrackerboy as the gameboy has limited memory. Rows in a stream can vary in size, with the minimum being 1 byte.

## Row format

`<chsel> [trackrow1] [trackrow2] [trackrow3] [trackrow4]`

### chsel

chsel is short for channel selection byte. This byte determines which channels will be affected by this row

Format

| Bit | Name               | Description                              |
|-----|--------------------|------------------------------------------|
| 0   | Track 1 note set   | If set, a note is to be played on CH1    |
| 1   | Track 2 note set   | If set, a note is to be played on CH2    |
| 2   | Track 3 note set   | If set, a note is to be played on CH3    |
| 3   | Track 4 note set   | If set, a note is to be played on CH4    |
| 4   | Track 1 effect set | If set, an effect(s) is to be run on CH1 |
| 5   | Track 2 effect set | If set, an effect(s) is to be run on CH2 |
| 6   | Track 3 effect set | If set, an effect(s) is to be run on CH3 |
| 7   | Track 4 effect set | If set, an effect(s) is to be run on CH4 |

### trackrow

`[note] [effect]`

trackrow determines the note, instrument and effects to play for a track. The structure of this row depends on the bits set in the `chsel` byte. For example, 0x03, has a trackrow for CH1 and CH2, with a note set and no effects.

#### note section

`<note> [instrumentId]`

the note section contains the note to play and an optional instrument setting. If `instrumentId` is omitted, then the previous instrument id is used. Therefore, the instrument byte changes the current instrument. The size of this section can range from 0 to 2 bytes.

Format

| Bits | Name           | Description                                 |
|------|----------------|---------------------------------------------|
| 0-6  | Note index     | index of the note to play in the note table |
|   7  | Instrument set | if set, an instrument id follows this byte  |

#### effect section

`<effectctrl> [effect1] [effect2] ... [effect7]`

The effect section determines an optional volume setting and up to 7 effects to set. The size of this section can range from 0 to 15 bytes. More effects set, more space used.

effectctrl (Effect control) Format

| Bits | Name           | Description                                                       |
|------|----------------|-------------------------------------------------------------------|
| 0-2  | Effect counter | Determines the number of effects set (0-7)                        |
| 3    | Volume set     | If set, the volume setting should update the volume for the track |
| 4-7  | Volume setting | The volume setting to use (not needed if bit 3 is cleared)        |

effect[1..7] Format

| Bits  | Name         | Description                                                 |
|-------|--------------|-------------------------------------------------------------|
| 0-3   | Effect index | The specific effect to set                                  |
| 4-7   | Parameter 1  | (Optional, depends on index) first parameter of the effect  |
| 12-15 | Parameter 2  | (Optional, depends on index) second parameter of the effect |

An effect can take 1 or 2 bytes, depends on the number of parameter the effect requires. For 2 parameter effects, the 2nd effect is stored in an extra byte (leaves 4 bits unused).

## Example

The following is a pattern of size 3. The resulting pattern stream is shown below. Note: only 1 effect per track is shown in the example to save space. The column in this example are: note, instrument, volume, effect.

```
| CH1          | CH2          | CH3          | CH4          |
|==============|==============|==============|==============|
| C-4 01 D ... | A-3 05 . A12 | ... .. . 000 | C-4 0F . ... |
| F-4 01 . ... | ... .. . ... | ... .. . ... | C-4 10 . ... |
| ... .. . ... | ... .. . ... | ... .. . ... | ... .. . ... |
```
Row 0: `0x6B 0x9B 0x01 0x95 0x05 0x01 0xA1 0x02 0x01 0x00 0x9B 0x0F`  
Row 1: `0x09 0x1D 0x9B 0x10`  
Row 2: `0x00`

## Notes

Rows are variable sized in the pattern stream, thus random access is not possible without searching from the start.

The above example would require 17 bytes in the ROM. A row in the stream can vary in size from 1-69 bytes. The 69 bytes is only possible if every column was set and used 2 parameter effects for all effects (can be done, but unlikely). So in general, the size of the row depends on how many columns are set.

In a stream, if an instrument is set, then a note MUST be set. However, the opposite is not true. When an instrument is not set (instrument byte omitted and bit 7 of note byte is cleared), the previously set instrument is used. By default, the previous instrument id is 0. In the example, the second row doesn't specify an instrument id in track 1 since it is the same as the last one that was set.
