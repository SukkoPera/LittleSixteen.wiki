If you decide to assemble a V3 board, there are a few things you should be aware of, and a few choices you will have to make.

## General
* Wherever you should use a 74LSxxx IC, you can replace it with a 74**HCT**xxx. This is actually recommended as it will save some power. Other variants might be compatible, but they haven't been tested. Do NOT use 74**HC**xxx.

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

|#|Range      | Content         |
|-|-----------|-----------------|
|1|$0000-$3FFF| Kernal          |
|2|$4000-$7FFF| Basic           |
|3|$8000-$BFFF| Function Low    |
|4|$C000-$FFFF| Function High   |

## RAM
*[Development Blog Link](https://hackaday.io/project/182543/log/201592-going-all-in-one)*

Your machine can either have 16 or 64 kB of internal RAM. For the former use 4416 chips at U5/6, for the latter use 4464 chips (note that **the silkscreen is incorrect**!). In both cases, set the JP4/5 jumpers accordingly. These jumpers can also force only 16 kB to be seen when you have installed 4464 chips, thus I'd really recommend going for these.

*[Development Blog Link](https://hackaday.io/project/182543/log/201039-in-your-memory)*

You can also go with 16 kB of internal RAM and then use [an external 64 kB expansion](https://github.com/SukkoPera/OpenC16RamExpansion): if pin Z on the Expansion connector is grounded, the internal RAM will be disabled. If for any reason you don't want this, cut jumper JP8 open on the back of the board.
