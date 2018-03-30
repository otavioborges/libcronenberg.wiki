# ACK/NACK #

Confirmation for receiving the packet, ACK for success, NACK for fail. Follows the structure bellow

## Possible values ##

| Offset | Name         | Description                          |
|--------|--------------|--------------------------------------|
| 0      | ACK/NACK     | 0x00 for NACK and 0x01 for ACK       |
| 1      | Sender ID    | The ID from whom sent the packet     |
| 2      | Packet ID    | The ID of the packet being confirmed |