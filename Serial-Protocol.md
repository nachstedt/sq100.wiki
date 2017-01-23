#Serial Communication with the SQ100
As a description of the protocol used for serial communication with the Arival SQ100 heart rate computer is not available, it has to be reverse engineered using some hints from the known communication protocol for the Globalsat GH625. Here, the current state of knowledge is documented.

## General message format
All exchanged messages follow a basic structure.

### Messages from PC to SQ100
|Start sequence | Payload Length | Command | Parameters | Checksum |
|---------------|----------------|---------|------------|----------|
| 1 Byte        | 2 Bytes        | 1 Byte  | N Bytes    | 1 Byte   |
The start sequence is always a byte with value 0x02.
The payload is given by the command and the corresponding parameters. Therefore, the payload length is N+1.

### Messages from SQ100 to PC
| Command | Payload Length | Parameters | Checksum |
|---------|----------------|------------|----------|
| 1 Byte  | 2 Bytes        | N Bytes    | 1 Byte   |
Here, the payload is simply given by the parameters data. The payload length is N.

### Checksum
The checksum for a given message is given by sequentially "xoring" the bytes of of the payload length and of the payload. 

    checksum = 0
    checksum^=payload_len[0]
    checksum^=payload_len[1]
    for b in payload:
        checksum^= b

## Obtaining all track headers from the device

### Request
Command: 0x78

No Parameters

### Answer
Command: 0x78

The parameters data is composed of blocks of 29 bytes each containing information about each tracks on the device. Each block is composed as follows:

| Bytes | Content                 |
|-------|-------------------------|
| 0     | year                    |
| 1     | month                   |
| 2     | day                     |
| 3     | hour                    |
| 4     | minute                  |
| 5     | second                  |
| 6-9   | number of track points  |
| 10-13 | total time of track     |
| 14-17 | total distance          |
| 18-19 | number of laps in track |
| 20-21 | *seems to be unused*    |
| 22-23 | memory block index      |
| 24-25 | *seems to be unused*    |
| 26-27 | id of track             |
| 28    | seems to be unused      |

## Obtaining a selection of tracks from the device

### Initial Request
Command: 0x80

The parameters consists of the number of tracks to obtain and the ids of the respective tracks.

| Bytes   | Content                           |
|---------|-----------------------------------|
| 0-1     | Number n of tracks                |
| 2-3     | Memory block index of first track |
| ...     |                                   |
| 2n-2n+1 | Memory block index of last track  |

### Get Next Request
Command: 0x81

No parameters

### Extended track information
Command: 0x80

For every requested track, the first message received from the SQ100 contains extended information on the track.
The parameters contain of 58 bytes with the following information:

| Bytes | Content                 |
|-------|-------------------------|
| 0     | year                    |
| 1     | month                   |
| 2     | day                     |
| 3     | hour                    |
| 4     | minute                  |
| 5     | second                  |
| 6-9   | number of track points  |
| 10-13 | total time of track     |
| 14-17 | total distance          |
| 18-19 | number of laps in track |
| 20-25 | seems to be unused (byte 23 contains an ununderstood 1) |
| 26-27 | id of track             |
| 28    | seems to be unused      |
| 29-30 | calories                |
| 31-32 | seems to be unused      |
| 33-34 | maximum speed           |
| 35    | maximum heart rate      |
| 36    | average heart rate      |
| 37-38 | ascending height        |
| 39-40 | descending height       |
| 41-42 | minimum height          |
| 43-44 | maximum height          |
| 45-57 | seems to be unused (byte 53 and 54 contain ununderstood 2s) |

### Lap information
Command: 0x80

The second message received for every track contains information about the laps of the given track

| Bytes | Content                            |
|-------|------------------------------------|
| 0     | year                               |
| 1     | month                              |
| 2     | day                                |
| 3     | hour                               |
| 4     | minute                             |
| 5     | second                             |
| 6-9   | number of track points             |
| 10-13 | total time of track                |
| 14-17 | total distance                     |
| 18-19 | number of laps in track            |
| 20-22 | *seems to be unused*               |
| 23    | *ununderstood (found a 1)*         |
| 24-27 | *seems to be unused*               |
| 28    | *ununderstood (found a 170)*       |
| 29-32 | lap 1: accrued time                |
| 33-36 | lap 1: total time                  |
| 37-40 | lap 1: total distance              |
| 41-42 | lap 1: calories                    |
| 43-44 | *seems to be unused*               |
| 45-46 | lap 1: maximum speed               |
| 47    | lap 1: max heart rate              |
| 48    | lap 1: average heart rate          |
| 49-50 | lap 1: minimum height              |
| 51-52 | lap 1: maximum height              |
| 53-65 | *seems to be unused*               |
| 66-67 | lap 1: index of first track points |
| 68-69 | lap 1: index of last track points  |
| 70-73 | lap 2: accrued time                |
| ...   |                                    |
| (29+41n+39)<br>-(29+41n+40) | lap n: index of last track points |

### Trackpoint information
Command: 0x80

Starting from the third message for a requested track, information about the individual trackpoints is submitted. Still, the general track information is contained as well.

| Bytes                  | Content                            |
|------------------------|------------------------------------|
| 0                      | year                               |
| 1                      | month                              |
| 2                      | day                                |
| 3                      | hour                               |
| 4                      | minute                             |
| 5                      | second                             |
| 6-9                    | number of track points             |
| 10-13                  | total time of track                |
| 14-17                  | total distance                     |
| 18-19                  | number of laps in track            |
| 20-23                  | start point index of this session  |
| 24-27                  | end point index of this session    |
| 28                     | *ununderstood (found a 85)*        |
| 29-32                  | point 0: latitude                  |
| 33-36                  | point 0: longitude                 |
| 37-38                  | point 0: altitude                  |
| 39-40                  | *seems to be unused*               |
| 41-42                  | point 0: speed                     |
| 43                     | point 0: heart rate                |
| 44-45                  | *seems to be unused*               |
| 46                     | point 0: interval time             |
| 47-53                  | *seems to be unused*               |
| ...                    |                                    |
| 29+25i-<br>29+25i+3    | point i: latitude                  |
| ...                    |                                    |
| 29+25i+17              | point i: interval time             |
| ...                    |                                    |
| 29+25n+17              | point n-1: interval time           |
| 29+25n+18-<br>29+25n+24| *seems to be unused*               |

### Download finished
Command: 0x8A

Once all requested data is submitted, a final message without parameters is submitted.

