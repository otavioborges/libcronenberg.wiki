# Packet Types #

The 6th byte on cronenberg packet is the type identifier.

## Possible values ##

| Value | Name              | Description                                                                       |
|-------|-------------------|-----------------------------------------------------------------------------------|
| 0x01  | Data packet       | Payload follows the data structure                                                |
| 0x02  | ACK / NACK        | Success or fail to any sent packet, identified by the sender+ID                   |
| 0x03  | Ping / Pong       | Request or response to check ping between stations                                |
| 0x04  | Packet Array      | Multiple packets being send, contains the offset for each following packet        |
| 0x05  | Sync              | This packet will be send as timestamp is 0. So further nodes can synchronize time |
| 0x06  | Request Sender ID | When working on a tree network a slave can request an ID from the central         |
| 0x07  | Response Sender ID| The central response with the designated sender ID for that node                  |