# Ping and Pong #

Packets used to determine the ping between nodes. The node will take note of timestamp when sending ping and stop when receiving pong. The time will be divide by two, that way each node will known the real timestamp by a packet arrival.

Timeout to receive a pong is 1 second.

| Offset | Name | Description  |
|--------|------|--------------|
| 0xDA   | Ping | The request  |
| 0xAD   | Pong | The response |