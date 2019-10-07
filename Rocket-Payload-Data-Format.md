This page describes the way that data from the payload is formatted for the ground station.

| Position | Data | Type |
| -------- | ---- | ---- |
| 0 (0x0) | Start marker "STR" | Char array (3 bytes) |
| 3 (0x03) | Decimal latitude | Double (8 bytes) |
| 11 (0x0B) | Decimal longitude | Double (8 bytes) |
| 19 (0x13) | Decimal altitude | Double (8 bytes) |
| 27 (0x1B) | Acceleration X | Double (8 bytes) |
| 35 (0x23) | Acceleration Y | Double (8 bytes) |
| 43 (0x2B) | Acceleration Z | Double (8 bytes) |
| 51 (0x33) | Rotation X | Double (8 bytes) |
| 59 (0x3B) | Rotation Y | Double (8 bytes) |
| 67 (0x43) | Rotation Z | Double (8 bytes) |
| 75 (0x4B) | Rotation W | Double (8 bytes) |
| 83 (0x53) | Airbrakes angle | Double (8 bytes) |
| 91 (0x5B) | Payload temperature | Double (8 bytes) |
| 99 (0x63) | Avionics temperature | Double (8 bytes) |
| 107 (0x6B) | Ambient temperature | Double (8 bytes) |
| 115 (0x73) | Main parachute deployed | Boolean (1 byte) |
| 116 (0x74) | Airbrakes angle | Double (8 bytes) |
| 124 (0x7C) | Payload battery level | Double (8 bytes) |
| 132 (0x84) | Avionics battery level | Double (8 bytes) |
| 140 (0x8C) | Airbrakes battery level | Double (8 bytes) |
| 148 (0x94) | Time epoch | Unsigned long integer (4 bytes) |
| 152 (0x98) | End marker "END" | Char array (3 bytes) |