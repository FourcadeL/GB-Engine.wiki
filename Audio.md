The audio engine has **four** Major components :

- audio
- tracker
- instruments
- sfx


The audio module handles hardware initialization, song playback, sound effect playback and CH3 wavetable.



## Audio

**Main audio module**
Contains the main audio control routines.

Control routines :
- Audio_init(b = playback speed)
- Audio_off()
- Audio_load song(\[hl\] = (8 bytes) song structure)
- Audio_start_song()
- Audio_stop_song()
- Audio_set_wave_pattern(\[hl\] = (16 bytes) wave pattern)

Timed_routines :
- Audio_update()


## SFX

**Sound effect module**
Handles sound effects on top of songs playback.

Control routines :
- sfx_request(a = sfx control byte)
	- sfx control byte has format : ``%ccpxxxxx``
		- ``%cc`` : channel
		- ``%p`` : priority bit (1 = high priority)
		- ``%xxxxx`` : sfx id

Timed_routines :
- sfx_update()

## Song format


## SFX format

The sfx handler can handle 32 sound effects (5 bits indexed).
Each sound effect is stored as a table.

- ``$xx, $xx, $xx, $xx, $xx`` : 5 bytes for register values, the values of registers NRx0, NRx1, NRx2, NRx3, NRx4.
- ``$cc`` : 1 control byte, the delay before the next register update in sound effect

Each table **must** be terminated by two bytes : ``$FF, $dd`` where ``$dd`` is the delay before giving back the handle for song playback on the channel.
