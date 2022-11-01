If you decide to assemble a V3 board, there are a few things you should be aware of, and a few choices you will have to make.

## General
* Wherever you should use a 74LSxxx IC, you can replace it with a 74HCTxxx. This is actually recommended as it will save some power. Do **NOT* use 74HCxxx.

## Errata
* D12 **MUST** be installed backwards (i.e.: cathode towards the round pad).
* R96 **MUST NOT** be installed.

## ESD Protection
*[Development Blog Link](https://hackaday.io/project/182543/log/201593-electricity-in-the-sky-with-diamonds)*

Commodore didn't care much for ESD protection on the C16. They started retrofitting some diodes after they must have had a lot of failures, but even those do not actually do much.
* If you want to do exactly what Commodore did, install 1n4148 diodes at D94-99.
* If you want to have much better ESD protection, solder [DT1042 ESD Suppressor Diodes](https://www.diodes.com/assets/Datasheets/DT1042-04SO.pdf) at U91-95. Unfortunately this is a surface-mount (and pretty small!) device but I couldn't find any through-hole equivalent.

**Only do one thing or the other**. This is something you want to decide right at the start, as soldering the SMT components is much easier if you do it first thing.

## ROMs
*[Development Blog Link](https://hackaday.io/project/182543/log/201592-going-all-in-one)*

* If you plan to install two separate KERNAL (U3) and BASIC (U4) ROMs, do not install U90 and put a blob of solder on the **left and center pads** of each of JP5/6/7. Note that the ROM pinout is directly compatible with W27C512 EEPROMs, just replicate the image as much as necessary to fill the ROM.
* Alternatively, you can put all ROM images into a single W27C512 EEPROM, which will save a bit of power and allow you to have the Plus/4 Function ROMs in your machine. In this case install a 74LS08 at U90, put a blob of solder on the **right and center pads** of each of JP5/6/7 and only install a single EEPROM at U4 with the images in the following order:

|Range      | Content         |
|-----------|-----------------|
|$0000-$3FFF| Kernal          |
|$4000-$7FFF| Basic           |
|$8000-$BFFF| Function Low    |
|$C000-$FFFF| Function High   |