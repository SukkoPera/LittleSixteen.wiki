If you decide to assemble a V3 board, there are a few things you should be aware of, and a few choices you will have to make.

## General
* Wherever you should use a 74LSxxx IC, you can replace it with a 74**HCT**xxx. This is actually recommended as it will save some power. Other variants might be compatible, but they haven't been tested. Do NOT use 74**HC**xxx.
* The board is designed to fit into a C64C-style case, which [you can buy new](https://icomp.de/shop-icomp/en/shop/product/c64c-case.html) in a number of different colors: I'd recommend *Retro Black*, of course! Note: no endorsement from/for iComp, this is just a practical matter.

## Errata
* D12 **MUST** be installed backwards (i.e.: cathode towards the round pad).
* R96 **MUST NOT** be installed.
* The silkscreen indications for U5/6 and U13 contain errors, see below.

## ESD Protection
*[Development Blog Link](https://hackaday.io/project/182543/log/201593-electricity-in-the-sky-with-diamonds)*

Commodore didn't care much for ESD protection on the C16. They started retrofitting some diodes after they must have had a lot of failures, but even those do not actually do much.
* If you want to do exactly what Commodore did, install 1n4148 diodes at D94-99.
* If you want to have much better ESD protection, solder [DT1042 ESD Suppressor Diodes](https://www.diodes.com/assets/Datasheets/DT1042-04SO.pdf) at U91-95. Unfortunately this is a surface-mount (and pretty small!) device but I couldn't find any through-hole equivalent.

**Only do one thing or the other**. This is something you want to decide right at the start, as soldering the SMT components is much easier if you do it first thing.

## ROMs
*[Development Blog Link](https://hackaday.io/project/182543/log/201592-going-all-in-one)*

* If you plan to install two separate KERNAL (U3) and BASIC (U4) ROMs, do not install U90 (C41 can be skipped, too) and put a blob of solder on the **left and center pads** of each of JP5/6/7. Note that the ROM pinout is directly compatible with W27C512 EEPROMs, just replicate the image as much as necessary to fill the ROM.
* Alternatively, you can put all ROM images into a single W27C512 EEPROM, which will save a bit of power and allow you to have the Plus/4 Function ROMs in your machine. In this case install a 74LS08 at U90, a 100nF ceramic capacitor at C41 and put a blob of solder on the **right and center pads** of each of JP5/6/7 and only install a single EEPROM at U4 with the images in the following order:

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

## CPU
*[Development Blog Link](https://hackaday.io/project/182543/log/200630-cpu)*

The CPU can now either be an original 7501/8501 or even a 6510, thanks to [Andrew Challis's adapter](http://hackjunk.com/2017/06/23/commodore-16-plus-4-8501-to-6510-cpu-conversion/) being integrated on the board:
* Use the bottom socket with an original MOS 7501/8501 and do not install D93 nor R93.
* Use the top socket with a MOS 6510 and solder a 1n4148 diode at D93 and a 10k resistor at R93. Note that this solution comes with a few compromises:
  * You will need to use [a KERNAL image modified by Andy](https://hackjunk.com/wp-content/uploads/2019/05/6510-kernals-c16-1.zip).
  * Disk fastloaders will not work.
  * The Datassette motor will spin whenever one of its keys is pressed, the computer will no longer be able to control it.

  I think these drawbacks are acceptable, as most fastloaders won't work anyway when using an SD2IEC which is what most people do these days, I guess, while the loss of tape control isn't much of an issue in itself. Make sure to send a small donation to Andy if you go this way.

## PLA
*[Development Blog Link](https://hackaday.io/project/182543/log/200796-play-for-today)*

An original MOS 251641 PLA can be used in the outer socket at U16. In this case, leave R80 and D80-85 empty.

Alternatively, it can be replaced with a GAL16V8 programmed with the equations from [Daniël Mantione's PLA16V8 project](https://www.freepascal.org/~daniel/c16pla/) installed in the inner socket. In this case, solder 1n4148 diodes at D80-85 and a 5.6k resistor at R80 (I'm pretty sure 4.7k, which is a more common value, will work just as well).

## Keyboard
The board is designed to accept an original C16 keyboard, C64/VIC20 ones won't work. If you need to tune the brightness of the LED, try different values at R14.

Note that while the footprint for U13 states that a 74LS245 can be used, it can't. If you don't have one, have a look at these:
* [Single Port Interface for Commodore 16 by Kinmami](https://www.pcbway.com/project/shareproject/Single_Port_Interface_for_Commodore_C16_keyboard_MOS_6529B_replacement_09a105c6.html)
* [MOS 6529 SPI full equivalent by D. Mantione](https://www.sellmyretro.com/offer/details/43923)