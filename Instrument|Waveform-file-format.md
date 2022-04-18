An instrument file (\*.tbi) contains a single Trackerboy instrument. A waveform file (\*.tbw) contains a single waveform. This document is a specification of the format used in both \*.tbi and \*.tbw files.

# Table of contents
1. [Structure](#structure)
2. [Header format](#header-format)
3. [Payload](#payload)

# Structure

A Trackerboy instrument consists of a header and a single INST or WAVE block (payload).

# Header format

The figure below defines the Header structure for both .tbi and .tbw files. These files
use a reduced version of the header used in module files. The fields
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
     | m. rev   | n. rev   | reserved            |
 28  +----------+----------+---------------------+
```

# Payload
The payload is single INST block for .tbi files, and a single WAVE block for .tbw files. See the module file format for the format of these blocks.
The format of these blocks are the same as the module ones except for one key detail: the id at the start is omitted.