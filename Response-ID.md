# Response Sender ID #

The central response with the sender ID for the node. The requesting UUID follows on the payload

Timeout to receive a pong is 1 second.

| Offset | Name | Description                  |
|--------|------|------------------------------|
| 0~24   | UUID | 128bit UUID from the sender  |
| 25     | ID   | The Sender ID for this node  |