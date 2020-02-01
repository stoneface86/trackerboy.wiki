DEPRECATED. This new [format](https://github.com/stoneface86/trackerboy/wiki/File-format) is used instead.

# Overview

Instruments, Songs and Waveforms are stored in tables and are addressable by a 1 byte identifier. These tables are saved to a file inside a module (\*.tbm) or individually (*.tbi, *.tbs, *.tbw). All multi-byte quantities are stored little-endian. The offset fields are used for integrity checking and are absolute offsets in the file.

## Table format 

| Offset | Size   | Type      | Description                      |
|--------|--------|-----------|----------------------------------|
| 0      | 4      | uint8_t[] | Signature, must be "TBOY"        |
| 4      | 1      | uint8_t   | Version of the table file format |
| 5      | 1      | uint8_t   | size of the table                |
| 6      | 1      | uint8_t   | table type code('I', 'S' or 'W') |
| 7      | 4      | uint32_t  | offset of table item data        |
| 11     | varies | varies    | table item data                  |
| varies | 3      | uint8_t[] | terminator, must be "END"        |

## Table item format

Each item in the table is stored with its id, name, and data in that order.
Note: '+' indicates a relative offset

| Offset | Size   | Type    | Description                  |
|--------|--------|---------|------------------------------|
| +0     | 1      | uint8_t | identifier                   | 
| +1     | varies | char[]  | name, null-terminated string |
| varies | varies | varies  | data (see below for details) |

### Instrument format

| Offset | Size   | Description     |
|--------|--------|-----------------|
| +0     | 1      | size of program |
| +1     | varies | program data    | 

### Song format

| Offset | Size   | Type      | Description         |
|--------|--------|-----------|---------------------|
| +0     | 4      | float     | tempo               |
| +4     | 1      | uint8_t   | rows per beat       |
| +5     | 1      | uint8_t   | speed               |
| +6     | 1      | uint8_t   | number of patterns  |
| +6     | 4      | uint32_t  | order data offset   |
| +10    | 4      | uint32_t  | pattern data offset |
| +14    | varies | uint8_t[] | order data          |
| varies | varies | uint8_t[] | pattern list        |

### Order format

| Offset | Size   | Type      | Description         |
|--------|--------|-----------|---------------------|
| +0     | 1      | bool      | loop flag           |
| +1     | 1      | uint8_t   | loop index          |
| +2     | 1      | uint8_t   | order list size     |
| +3     | 4      | uint32_t  | order list offset   |
| +7     | varies | uint8_t[] | order list          |

### Pattern format

| Offset | Size   | Type      | Description         |
|--------|--------|-----------|---------------------|
| +0     | 1      | uint8_t   | number of rows      |
| +1     | varies | uint8_t[] | row data            |

### Waveform format

| Offset | Size   | Type      | Description         |
|--------|--------|-----------|---------------------|
| +0     | 16     | uint8_t[] | waveform data       |


