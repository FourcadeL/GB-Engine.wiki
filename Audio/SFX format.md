The sfx handler can handle 32 sound effects (5 bits indexed).
Each sound effect is stored as a table.

- ``$xx, $xx, $xx, $xx, $xx`` : 5 bytes for register values, the values of registers NRx0, NRx1, NRx2, NRx3, NRx4.
- ``$cc`` : 1 control byte, the delay before the next register update in sound effect

Each table **must** be terminated by two bytes : ``$FF, $dd`` where ``$dd`` is the delay before giving back the handle for song playback on the channel.
