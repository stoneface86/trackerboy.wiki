A module file (\*.tbm) can be used by this tracker. Each module has a header
followed by a payload.

# Header format

The figure below defines the Header structure used in all file types. All
multi-byte fields are stored in little-endian. The size of the header is a
fixed 160 bytes, with any unused space marked as reserved. Reserved fields can
be utilized for future revisions of the format. Reserved fields should be set
to zero, but this is not enforced.

The format of the header past offset 25 depends on the rev or revision. The
format below is shown for the current revision. Any changes made past this
offset will most likely affect only the reserved section of the header.

```

     +0         +1         +2        +3
 0   +-------------------------------------------+
     |                                           |
     | signature ( TRACKERBOY )                  |
     |                                           |
 12  +-------------------------------------------+
     | version major                             |
 16  +-------------------------------------------+
     | version minor                             |
 20  +-------------------------------------------+
     | version patch                             |
 24  +----------+----------+---------------------+
     | rev      |
     +----------+

     ======= FORMAT BELOW DEPENDS ON REV! ========

                +----------+---------------------+
                | system   | customFramerate     |
 28  +----------+----------+---------------------+
     |                                           |
     |                                           |
     |                                           |
     | title                                     |
     |                                           |
     |                                           |
     |                                           |
     |                                           |
 60  +-------------------------------------------+
     |                                           |
     |                                           |
     |                                           |
     | artist                                    |
     |                                           |
     |                                           |
     |                                           |
     |                                           |
 92  +-------------------------------------------|
     |                                           |
     |                                           |
     |                                           |
     | copyright                                 |
     |                                           |
     |                                           |
     |                                           |
     |                                           |
 124 +----------+----------+----------+----------+
     | icount   | scount   | wcount   |          |
 128 +---------------------+----------+          +
     |                                           |
     |                                           |
     |                                           |
     |                                           |
     | reserved                                  |
     |                                           |
     |                                           |
     |                                           |
     |                                           |
 160 +-------------------------------------------+
```

## Signature

Every trackerboy file begins with this signature `\0TRACKERBOY\0` in order to
identify the file as a trackerboy file.

## Version

Version information is stored as three 4-byte words. This information
determines which version of trackerboy that created the file. Versioning is
maintained by keeping a major and minor version, followed by a patch number.
For example, if the trackerboy version is v1.0.2, then the header's version
fields will contain 0x1 0x0 and 0x2 for major, minor and patch, respectively.

## Revision (rev)

The revision is the version of the file format specification. Starts at 0 and
is incremented whenever a change is made to the layout of the header or payload
structures.

If the current file revision is larger than an existing file's revision,
trackerboy will still be able to load or save it as the old revision (backwards
compatible). Saving a file with an older revision save it under the current
revision, this is known as upgrading. 

Trackerboy will not attempt to read files with a larger revision than the
current one, as forward compatibility is not supported.

Note that the revision will not change until trackerboy is released (major
version 1), therefore, the file format is subject to changes **at any moment**
during the development phase.

## System

The system field determines which gameboy model this module is for. Since the driver
is updated every vblank, the system field determines the framerate, tick rate or
vblank interval for the driver. The available choices are listed in the table:

| Value | System name | Tick rate |
|-------|-------------|-----------|
| 0x0   | DMG         | 59.7 Hz   |
| 0x1   | SGB         | 61.1 Hz   |
| 0x2   | Custom      | varies    |

If the system is custom, then a custom tick rate is used instead of the system's
vblank. The custom tick rate is stored in the `customFramerate` field of the
header.

For new modules the DMG system is selected.

## Author information

The strings at the end of the header contain information about the author of
the file. Each is string is 32-bytes and should be null-terminated. If the
string is not null-terminated, trackerboy will terminate it automatically when
reading in the file (so there is a maximum of 32 chars per string).

Note that the size and naming of these strings are identical to the ones in
*.gbs file format. This is intentional, as exporting to gbs is a planned
feature.

# Payload

The payload is located right after the header (offset 160). It is a variable
number of "blocks" or tagged data with a size.

The following types are used throughout the format specification:
| type name | size  | description                                                    |
|-----------|-------|----------------------------------------------------------------|
| biased u8 | 1     | unsigned 8-bit integer, biased form (0-255) => (1-256)         |
| u8        | 1     | unsigned 8-bit integer                                         |
| lstring   | 1-256 | length-prefixed string, string data prefixed by a 1 byte length |
| u16       | 2     | unsigned 16-bit integer                                        |
| u8bool    | 1     | boolean as an unsigned 8-bit integer (0 for false, 1 for true) |
| TrackRow  | 8     | Pattern row data for a track                                   |

## Block format
A block contains a id, which determines the type of data contained in the
block, and a length for the contained data.
| Offset | Size   | Description |
|--------|--------|-------------|
| 0      | 4      | Id          |
| 4      | 4      | Length      |
| 8      | varies | data        |


## Block types
| Identifier | Description                          |
|------------|--------------------------------------|
| "COMM"     | User set comment data for the module |
| "SONG"     | Block containing a single song       |
| "INST"     | Block containing a single instrument |
| "WAVE"     | Block containing a single waveform   |

## Block ordering

Blocks are stored categorically by type in the following order:
| Order | Identifier | Count |
|-------|------------|-------|
| 1     | COMM       | 1     |
| 2     | SONG       | 1-256 |
| 3     | INST       | 0-64  |
| 4     | WAVE       | 0-64  |

## COMM block format

The COMM block just contains a string that contains the user's comment data.
The string is not null-terminated since the size of the string is the size of
the block. If the user has no comment set, then this block is empty
(blocksize = 0).

## SONG block format

The SONG block contains the data for a single song. Songs are stored in the
same order as they were in the module's song list. The first song block is
song #0 and so on.

The first part of this data is the song name, stored as a length-encoded
string. The first byte is the length of the string, and the string data follows
after this byte.

After the name follows the song format record
| Offset | Size | Type      | field name     |
|--------|------|-----------|----------------|
| +0     | 1    | biased u8 | rowsPerBeat    |
| +1     | 1    | biased u8 | rowsPerMeasure |
| +2     | 1    | u8        | speed          |
| +3     | 1    | biased u8 | patternCount   |
| +4     | 1    | biased u8 | rowsPerTrack   |
| +5     | 2    | u16       | numberOfTracks |

Next is the song order, an array of OrderRow records with the dimension being
the patternCount field from the song format record



