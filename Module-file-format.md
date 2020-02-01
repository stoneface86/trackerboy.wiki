DEPRECATED. This new [format](https://github.com/stoneface86/trackerboy/wiki/File-format) is used instead.

A trackerboy module file (\*.tbm), contains songs, instruments, waveforms and information about the artist. This file is composed of a header and table data. For details on the format of tables, see [Table file format](https://github.com/stoneface86/trackerboy/wiki/Table-file-format). All multi-byte fields are stored in little-endian. All offset fields are absolute.

# Header

| Offset | Size   | Type      | Description                         |
|--------|--------|-----------|-------------------------------------|
| 0      | 12     | uint8_t[] | signature, must be `"~TRACKERBOY~"` |
| 12     | 12     | char[]    | version string, null-terminated     |
| 24     | 1      | uint8_t   | revision                            |
| 25     | 32     | char[]    | title string, null-terminated       |
| 57     | 32     | char[]    | artist string, null-terminated      |
| 89     | 32     | char[]    | copyright string, null-terminated   |
| 121    | 4      | uint32_t  | Instrument table offset             |
| 125    | 4      | uint32_t  | Song table offset                   |
| 129    | 4      | uint32_t  | Waveform table offset               |
| 133    | varies | Table     | Instrument table                    |
| varies | varies | Table     | Song table                          |
| varies | varies | Table     | Waveform table                      |
| varies | 3      | uint8_t[] | terminator, must be `"END"`         |
