# Data Packet #

Contains data from sensor and any other readings from the node. Each entry on the payload follows the table bellow:

| Offset       | Name        | Description                                                                   |
|--------------|-------------|-------------------------------------------------------------------------------|
| 0~1          | Node ID     | The ID owner of the given data                                                |
| 2~3          | Timestamp   | Millisecons after the packet Timestamp that this data was generated           |
| 4            | Data Format | The format of the data being send, the table bellow shows each possible value |
| 5,5-6 or 5-8 | Data Value  | The value of the data                                                         |

## Data formats ##

Each possible data to be transmitted is descripbed bellow:

| Value | Name           | Size (in bytes) | Description                                                               |
|-------|----------------|-----------------|---------------------------------------------------------------------------|
| 0x00  | Booleans       | 1               | Eight boolean values                                                      |
| 0x01  | Unsigned short | 1               | One byte unsigned integer                                                 |
| 0x02  | Signed short   | 1               | One byte unsigned integer (two bit complement)                            |
| 0x03  | Unsigned int   | 2               | Two bytes unsigned integer                                                |
| 0x04  | Signed int     | 2               | Two bytes unsigned integer (two bit complement)                           |
| 0x05  | Unsigned long  | 4               | Four bytes unsigned integer                                               |
| 0x06  | Signed int     | 4               | Four bytes unsigned integer (two bit complement)                          |
| 0x07  | Float          | 4               | Decimal data following [IEEE 754](https://pt.wikipedia.org/wiki/IEEE_754) |