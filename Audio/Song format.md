Every track playable by the audio engine are described by a song file.
This file defines **three types** of data :
- **Instruments** : Sound register control abstraction
- **SongBlocks** : Arrays of 8bit instructions interpreted by the trackers
- **Songs** : A collection of initial SongBlocks

#### Instrument format
Instruments are defined in **two parts** :
- Four **instrument definition** bytes for hardware registers *NRx0*, *NRx1*, *NRx2* and *NRx4*
- A **volume envelope** :  array of instrument volume control bytes :
	- `%10000000` : terminaison control byte
	- `%000xxxxx` : volume control byte -> x is a 5bit signed integer to offset volume from base
	- `%01xxxxxx` : wait control byte -> x is a 6bit integer for number of frame to wait before next instruction read

Instrument are updated at every *audio_update()* call, if a new note is requested, it is played with the specified hardware register values.
Volume is then updated following the volume envelope.

A **blank note** can be requested to stop the currently playing note.
its value is : `%01011111`


#### SongBlock format

The songblock format is tighty link to the traker's [[Audio#Tracker#State Machine|state machine]]
The control bytes are divided in control category :
- note requests :
	- Play note `%0xxxxxxx` -> x = 7 bit note index (see [[Notes table]])
	- Play empty : `%01011111` -> play an *blank* note (stop previous note)
- set instructions :
	- Set base volume : `%0110xxxx` -> x = 4 bit volume value
	- Set current instrument : `%0111xxxx` -> x = 4 bit instrument index
	- Set wait timer : `%11xxxxxx` -> x = 6 bit wait value
	- Set repeat counter : `%101xxxxx` -> x = 5 bit repeat value
	- Set return : `%10000001` *set return pointer to current instruction*
- Control instructions :
	- Jump to block : `%10001010` -> next 2 bytes are the block address (little endian) *jump tracker to block*
	- Call block : `%10001011` -> next 2 bytes are the block address (little endian) *tracker call to block*
	- End of block : `%10001000` *end of current block pop stack and return to execution of previous block*
	- Reset stack : `%10001001` *empties tracker call stack*
	- Return : `%10000110` *set current execution to return pointer*
	- Conditional return : `%10000111` *if repeat counter is !0, set current execution to return pointer and decreases repeat counter, else continue to next instruction*
	- Global return : `%10000100` *set current execution to start of block*
	- Conditional global return : `%10000101` *if repeat counter is !0, set current execution to return pointer and decreases repeat counter, else continue to next instruction*
	- End : `%10000000` *stops tracker*



#### Songs format

