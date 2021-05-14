# Sega Genesis Model 2 VA0 - VA1.8

## Mini Din9 Issue
As with all of the Model 2 Geneses, the Mini 9p DIN is subject to wear after a time, and depending on the condition of the Sega Genesis you're installing the Triple Bypass into, it may be worn. You may want to test your DIN for a solid connection, but if you notice a signal is cutting out or there is no continuity from the pins to the port, it is a likely culprit. If your DIN is overly loose to a cable, it can result in a "loose" connection resulting in color or audio signals cutting out. This is typical of many well worn Geneses, but thankfully new replacement DINs are available.

__Mini Din9__

MD-90SM
* [DigiKey](https://www.digikey.com/en/products/detail/cui-devices/MD-90SM/145323)
* [Mouser](https://www.mouser.com/ProductDetail/CUI-Devices/MD-90SM?qs=WyjlAZoYn53AvrHguf2LdQ%3D%3D)

OR

KMDGX-9S-BS-1
* [DigiKey](https://www.digikey.com/en/products/detail/kycon-inc/KMDGX-9S-BS-1/10127398)
* [Mouser](https://www.mouser.com/ProductDetail/Kycon/KMDGX-9S-BS-1?qs=%2Fha2pyFaduhWcHqczobBQP1pgh9ydUVijMFtZy6jVaWDuaAX2w5rQg%3D%3D)

## Preparing the Genesis
Before installing the Triple Bypass Board, it's recommended that you read through this section carefully and determine what modifications are to be made.  Many of these changes will need to be performed before the Triple Bypass Board is installed.  Removing this board is not impossible, but is difficult without a desoldering station and some patience.

### Sever RGB Lines & Remove EMI Filter (EM3)
It is recommended that you cut the traces to the R, G, and B lines in order to isolate the signals exlusively from the Triple Bypass Board. Removing the EMI filter (EM3) will remove the 5v connection from the DIN as well. This can be done by flooding the 3 vias with solder and gently pushing the pins through. This will result in a cleaner picture and less video noise overall in the output. 

[![](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/Gen2VA0%20-%20DIN%20-%20Preview.png?raw=true)](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/Gen2VA0%20-%20DIN.png?raw=true) 

![](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/M2VA0%20-%20DIN%20-%20Preview.png?raw=true)

### Capacitors

As it is necessary to remove some electrolytic capacitors for this install, it's a good idea to replace the other capacitors if that hasn't already been done on your Genesis.  Capacitor lists are available at Console5.com and kits are also available there for purchase.






***
