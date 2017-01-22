#Serial Communication with the SQ100
As a description of the protocol used for serial communication with the Arival SQ100 heart rate computer is not available, it has to be reverse engineered using some hints from the known communication protocol for the Globalsat GH625. Here, the current state of knowledge is documented.

## General message format
All exchanged messages follow a basic structe.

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


