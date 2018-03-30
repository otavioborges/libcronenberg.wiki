# Packet Array #

If several packets wants to be send in a once. Will help realize the task. The packet structure follows the default cronenberg format, but following packets will be lead this and offsets and quantity will be displayed by **Packet Array**. The table bellow shows the structure:

Timeout to receive a pong is 1 second.

| Offset  | Name          | Description                                        |
|---------|---------------|----------------------------------------------------|
| 0       | Packet Qty.   | Informs the quantity of leading packets. MAx.: 10; |
| n*(0~1) | Packet Offset | The offset from the ending of this packet header (0xFA), will be repeated accordinly with the leading packets described in **Packet Qty.* |