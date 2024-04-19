* GBA Communication is done via UART


# UART over Arduino
* https://docs.arduino.cc/tutorials/nano-every/run-4-uart/
* 

# GBA UART Demo
* https://github.com/stuij/gba-serial-adventures


# Battle Chip Gate
Reference: https://shonumi.github.io/articles/art16.html

Battle Chip Gate Protocols:
https://shonumi.github.io/dandocs.html#bcg 


* BattleChip Gate (Advanced) - 0xFFC6
* Progress Gate - 0xFFC7
* Beast Gates
    * Unknown - 0xFFC4
    * Falzar - 
    * Gregar - 


GBA Returned Start Signal:
```
0x0000
0xA---
0xA---
0xA---
0x8FFF
0xA---
0x0000
```
| Game | Value |
| ---- | ------ |
| MMZ3 | 0xA380 |
| MMBN4.5 | 0xA3D0 |
| MMBN5 | ? |
| MMBN6 | 0xA6C0 |