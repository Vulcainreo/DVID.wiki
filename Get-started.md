When you have build your DVID board, you must flash Atmega328p fuse to use the full internal clock frequency.

```bash
avrdude -v -patmega328p -P/dev/ttyUSB0 -U lfuse:w:0xE2:m -cusbasp
```