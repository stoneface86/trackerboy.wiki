A piece file contains an individual piece of a module that can be imported to an existing module. A piece can contain a single instrument (\*.tbi), song (\*.tbs) or waveform (\*.tbw). This document is a specification of the format used in all piece files.

# Table of contents
1. [Structure](#structure)
2. [Header format](#header-format)
3. [Payload](#payload)

# Structure

A piece consists of a header and a single INST, SONG or WAVE block (payload).

# Header format

The figure below defines the Header structure for all piece files. These files
use a reduced version of the header used in the module file format. The fields
are exactly the same as the module format, see that specification for more info.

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
     | m. rev   | n. rev   |
 28  +----------+----------+
```

# Payload
The payload is single INST block for .tbi files, a single SONG block for .tbs files or a single WAVE block for .tbw files.
See the module file format for the format of these blocks.
The format of these blocks are the same as the module ones except for one key detail for INST and WAVE blocks:
the id at the start is omitted.