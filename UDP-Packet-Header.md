The UDP Packet Header is the small structure (2 or 6 bytes) that appears at the top of every packet sent by Avara.  Here is the basic structure of the UDP Packet Header.

| Field | Size<br/>(bytes) | Required | Description |
| ----- | :--------------: | :------: | :---------- |
| LastReceivedSerial   | 2 | Yes      | The last serial number received by the sender plus 1 if there is an AckMap field to follow.  This is why serial numbers in Avara are always even, the first bit is used as a flag here in the packet header. |
| AckMap               | 4 | if LastReceivedSerial is odd | A bitmap showing ... |
