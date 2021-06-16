A module file (\*.tbm) or a table file (\*.tbi, \*.tbs or \*.tbw) can be used by this tracker. Each file has a header followed by a payload.

# Header format

The figure below defines the Header structure used in all file types. All multi-byte fields are stored in little-endian. The size of the header is a fixed 160 bytes, with any unused space marked as reserved. Reserved fields can be utilized for future revisions of the format. Reserved fields should be set to zero, but this is not enforced.

```
     +0     +1     +2     +3
 0   +---------------------------+
     |                           |
     | signature ( TRACKERBOY )  |
     |                           |
 12  +---------------------------+
     | version major             |
 16  +---------------------------+
     | version minor             |
 20  +---------------------------+
     | version patch             |
 24  +------+------+-------------+
     | rev  | type | reserved0   |
 28  +------+------+-------------+
     |                           |
     |                           |
     |                           |
     | title                     |
     |                           |
     |                           |
     |                           |
     |                           |
 60  +---------------------------+
     |                           |
     |                           |
     |                           |
     | artist                    |
     |                           |
     |                           |
     |                           |
     |                           |
 92  +---------------------------|
     |                           |
     |                           |
     |                           |
     | copyright                 |
     |                           |
     |                           |
     |                           |
     |                           |
 124 +---------------------------+
     |                           |
     |                           |
     |                           |
     |                           |
     | reserved1                 |
     |                           |
     |                           |
     |                           |
     |                           |
 160 +---------------------------+
```

## Signature

Every trackerboy file begins with this signature `\0TRACKERBOY\0` in order to identify the file as a trackerboy file.

## Version

Version information is stored as three 4-byte words. This information determines which version of trackerboy that
created the file. Versioning is maintained by keeping a major and minor version, followed by a patch number. For example, if the trackerboy version is v1.0.2, then the header's version fields will contain 0x1 0x0 and 0x2 for major, minor and patch, respectively.

## Revision (rev)

The revision is the version of the file format specification. Starts at 0 and is incremented whenever a change is made to the layout of the header or payload structures.

If the current file revision is larger than an existing file's revision, trackerboy will still be able to load or save it as the old revision (backwards compatible). The file can be upgraded to the latest revision if desired. This is known as upgrading. All new files will use the current revision.

Trackerboy will not attempt to read files with a larger revision than the current one, as forward compatibility is not supported.

Note that the revision will not change until trackerboy is released (major version 1), therefore, the file format is subject to changes **at any moment** during the development phase.

## Type

This byte defines the type of file that follows the header.

| Value | Extension | Description                                                        |
|-------|-----------|--------------------------------------------------------------------|
| 0x0   | .tbm      | Module file, payload contains instrument, waveform and song tables |
| 0x1   | .tbi      | Instrument file, payload contains instrument table                 |
| 0x2   | .tbs      | Song file, payload contains song list                              |
| 0x3   | .tbw      | Wave file, payload contains wave table                             |

A file with a type not listed in the above table will not be read.

## Author information

The strings at the end of the header contain information about the author of the file. Each is string is 32-bytes and should be null-terminated. If the string is not null-terminated, trackerboy will terminate it automatically when reading in the file.

Note that the size and naming of these strings are identical to the ones in *.gbs file format. This is intentional, as exporting to gbs is a planned feature.

# Payload

The payload is located right after the header (offset 160). It is a fixed number of "blocks" or tagged data with a size.

## Block format
A block contains a id, which determines the type of data contained in the block, and a length for the contained data.
| Offset | Size   | Description |
|--------|--------|-------------|
| 0      | 4      | Id          |
| 4      | 4      | Length      |
| 8      | varies | data        |

## Table payload

The format of the table payload starts with the size of the table (2 bytes). It is then followed by an array of item data.

### Item data format

| Offset | Size   | Description                          |
|--------|--------|--------------------------------------|
| 0      | 1      | Identifier                           |
| 1      | varies | name of item, null-terminated string |
| varies | varies | Item data (see the formats below)    |

## Module payload

The format of the module payload is just the payloads of types 0x1, 0x2 and 0x3, in that order (instrument, song and waveform tables). Because the size of each table is variable, each table will need to be read in order.