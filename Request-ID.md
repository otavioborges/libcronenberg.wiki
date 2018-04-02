# Request Sender ID #

On tree networks a node can request a sender ID from the central, providing an UUID on the payload.

Timeout to receive a pong is 1 second.

| Offset | Name | Description                  |
|--------|------|------------------------------|
| 0~24   | UUID | 128bit UUID from the sender  |