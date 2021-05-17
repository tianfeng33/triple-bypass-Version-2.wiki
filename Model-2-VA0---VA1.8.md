# Sega Genesis Model 2 VA0 - VA1.8

## Preparing the Genesis
Before installing the Triple Bypass Board, it's recommended that you read through this section carefully and determine what modifications are to be made.  Many of these changes will need to be performed before the Triple Bypass Board is installed.  Removing this board is not impossible, but is difficult without a desoldering station and some patience.

### Remove 5V From DIN

The 3BP board can be powered by the 5v coming in from the DIN via, but tests have shown that this power source will leave video noise, so it's best to remove it.  This is done by removing the EMI Filter (EM3) next to the DIN.  This is accomplished by flooding the vias with solder and it should fall right out.

[![](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/VA0VA1.8/M2VA0%20-%20DIN%20Bottom%20-%20Preview.png)](https://raw.githubusercontent.com/tianfeng33/triple-bypass-Version-2/master/Install/VA0VA1.8/M2VA0%20-%20DIN%20Bottom.jpg) [![](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/VA0VA1.8/M2VA0%20-%20DIN%20Top%20-%20Preview.png?raw=true)](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/VA0VA1.8/M2VA0%20-%20DIN%20Top.png?raw=true)

### Prepare Pins

It's important to thin out the solder on the DIN pins so that the board can fit over these pins and make a solid connection.  This is typically done by using solder braid.  You can introduce new solder to make the process easier.  You can test fit the board over it when you believe that there is sufficient clearance.

While test-fitting the board, you will see the legs from other components protruding from the board.  It is important that the Triple Bypass Board remains as snug as possible on the pins and close to the main PCB.  You should trim these component legs down using flush cuts. Be mindful of the legs flying off when clipped 👓.

[![](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/VA0VA1.8/M2VA0%20-%20Trimming%20-%20Preview.png?raw=true)](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/VA0VA1.8/M2VA0%20-%20Trimming.png)

### Sever RGB Lines 
It is recommended that you cut the traces to the R, G, and B lines in order to isolate the signals exclusively from the Encoder to get the cleanest signal to the Triple Bypass Board. I recommend using a craft knife to carefully cut through the RGB traces in 2 separate places to ensure the cut.  Test for continuity to ensure that they are truly severed.  

[![](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/VA0VA1.8/MSVA0%20-%20RGB%20-%20Preview.png?raw=true)](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/VA0VA1.8/MSVA0%20-%20RGB.png?raw=true)

__OPTIONAL__
If you'd prefer to keep the composite video signal, there is another method outlined at the bottom.



### Audio Modification

As it is necessary to remove some electrolytic capacitors for this install, it's a good idea to replace the other capacitors if that hasn't already been done on your Genesis.  Capacitor lists are available at Console5.com and kits are also available there for purchase.

__List of Components to Remove__

`CE1 CE2 CE4 CE5 CE8 CE10 CE31 CE32 R21 R22 R24`

__List of Components to Remove and Bridge__

`R72 R73`

[![](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/VA0VA1.8/M2VA0%20-%20Audio%20-%20Preview.png?raw=true)](https://github.com/tianfeng33/triple-bypass-Version-2/blob/master/Install/VA0VA1.8/M2VA0%20-%20Audio.png)

## Installing the Triple Bypass


# Preserve Composite Video
Coming Soon!
