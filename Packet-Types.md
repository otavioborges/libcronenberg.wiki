# Packet Types #

The 6th byte on cronenberg packet is the type identifier.

## Possible values ##

| Value | Name         | Description                                                                      |
|-------|--------------|----------------------------------------------------------------------------------|
| 0x01  | Data packet  | Payload follows the data structure                                               |
| 0x02  | ACK          | Response to any send packet, identified by the sender+ID                         |
| 0x03  | NACK         | Error receiving the packet, identified by sender+ID                              |
| 0x04  | Ping         | Request to check ping between stations                                           |
| 0x05  | Pong         | Response to Ping                                                                 |
| 0x06  | Packet Array | Multiple packets being send, contains the offset for each following packet       |
| 0x07  | Sync         | This packet will be send as timestamp is 0. So further nodes can sychronize time |