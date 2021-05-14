# Sega Genesis Model 2 VA0 - VA1.8

## Preparing the Genesis
Before installing the Triple Bypass Board, it's recommended that you read through this section carefully and determine what modifications are to be made.  Many of these changes will need to be performed before the Triple Bypass Board is installed.  Removing this board is not impossible, but is difficult without a desoldering station and some patience.

### Prepare Pins

It's important to thin out the solder on the DIN pins so that the board can fit over these pins and make a solid connection.  This is typically done by using solder braid.  You can introduce new solder to make the process easier.  You can test fit the board over it when you believe that there is sufficient clearance.

While test-fitting the board, you will see the legs from other components protruding from the board.  It is important that the Triple Bypass Board remains as snug as possible on the pins and close to the main PCB.  You should trim these component legs down using flush cuts. Be mindful of the legs shooting off when clipped.

[![](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/M2VA0%20-%20Trimming%20-%20Preview.png?raw=true)](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/M2VA0%20-%20Trimming.png)

### Sever RGB Lines & Remove EMI Filter (EM3)
It is recommended that you cut the traces to the R, G, and B lines in order to isolate the signals exclusively from the Triple Bypass Board. I recommend using a craft knife to carefully cut through the RGB pins in the 2 places indicated.  Test for continuity to ensure that they are truly severed.

Then remove the EMI filter (EM3), w hich will disrupt the 5v connection from the DIN. This can be done by flooding the 3 vias with solder and gently pushing the pins through. This will result in a cleaner picture and less video noise overall in the output. 

Bottom / Top

[![](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/Gen2VA0%20-%20DIN%20-%20Preview.png?raw=true)](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/Gen2VA0%20-%20DIN.png) [![](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/M2VA0%20-%20DIN%20-%20Preview.png?raw=true)](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/M2VA0%20-%20DIN.png)

### Audio Modification

As it is necessary to remove some electrolytic capacitors for this install, it's a good idea to replace the other capacitors if that hasn't already been done on your Genesis.  Capacitor lists are available at Console5.com and kits are also available there for purchase.

__List of Components to Remove__

`CE1 CE2 CE4 CE5 CE8 CE10 CE31 CE32 R21 R22 R24`

__List of Components to Remove and Bridge__

`R72 R73`

[![](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/M2VA0%20-%20Audio%20-%20Preview.png?raw=true)](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/M2VA0%20-%20Audio.png)

## Installing the Triple Bypass



