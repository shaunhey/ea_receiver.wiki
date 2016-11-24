#Elster EnergyAxis LAN (EA_LAN)

##General Observations
* EA_LAN is a mesh network that operates in the 915MHz ISM (902-928MHz) band.
* The Elster Rex2 (R2S) electric meter is powered by the [Texas Instruments CC1101](http://www.ti.com/product/CC1101) / [CC1110](http://www.ti.com/product/CC1110-CC1111) [1]
* Messages are transmitted in one of two modes:
  * Mode 1
    * 35.5555kBaud
    * Manchester encoding
  * Mode 2
    * 142.222kBaud
    * NRZ encoding
* Each message starts with a (TODO: ??ms) preamble consisting of alternating low/high symbols at 35.5555kBaud
* After (TODO: ??ms), a double high is seen, followed by (TODO: ??ms) of high/low.
* Following the preamble, one of two sync words are seen:
  * Mode 1 - 0x55A59AA6
  * Mode 2 - 0x9A99A656
* In the case of mode 2, the transmission then switches to 142.222kBaud NRZ encoding.

TODO: add screenshots

##Example Messages
###Mode 1
```
280800a14625000000001c00220b2e4a0000000000000000400007000b082100208066e893b707018dfb
```
###Mode 2
```
00360100a146258066e8931c051000005600000000001f086a7e000a00179e179d0600269600273784eb00360038009e00a001dd01e3faa3
```

##References
[1] https://www.ifixit.com/Teardown/Elster+REX2+Smart+Meter+Teardown/5710/1#s25020