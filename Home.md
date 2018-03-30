# Cronenberg RAW data packet #

Cronenberg deals with raw data, like sensor data, pushes in one byte stream so is undertandable on both sides

## Packet Structure ##

Packets are created so can be parsed on whatever point they're catch on. The basic cronenberg follows the defined schema:

| Offset          | Name        | Value | Description |
|-----------------|-------------|-------|-------------|
| 0               | Header      | 0xFB  | Packet initializer all trasmitted packets must start with 0xFB |
| 1               | Length      | N/A   | Packet lenght (minus header and this one), beign N the length transmitted the Nth byte after must be 0xFA |
| 2~5             | Timestamp   | N/A   | Timestamp of the packet generation, epoch or reference depend on implementation |
| 6               | Packet Type | N/A   | The type of the cronenberg packet            |
| 7               | Sender      | N/A   | ID of the sender                             |
| 8               | Destination | N/A   | ID of the destination                        |
| 9               | Packet ID   | N/A   | Incremental packet ID to be used on ACK/NACK |
| 10~(Len-2)      | Payload     | N/A   | Data on packet                               |
| (Len-1)~(Len)   | Checksum    | N/A   | ModBUS CRC-16 checksum from bytes 0~(Size-2) |
| (Len+1)         | Footer      | 0xFA  | Terminator byte for integrity check          |

## Packet Types ##

Possible values are on [Packet Types](Packet-Types)
