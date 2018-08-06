# Relays for 3-phase AC
In order to control the load variation, relays were installed and used to switch ON or OFF the resistors in the load. Relays are an electromechanical device that acts as a switch and can be controlled by a low power input signal. The switching contacts are able to handle high currents, which is necessary for this high-power load that can draw up to 10 amperes. In contrast, the input signal can be provided by a low-power source, such as a 5-V microcontroller signal. Using these relays, we can provide balanced and unbalanced 3-phase loads.

## Arrangement of Relays
The SG-Load uses a combination of resistors in parallel to vary the amount of loading. The other 2 phases have this same configuration. In order to switch the resistor ON or OFF, a relay is connected in series with each resistor to close or open the path for that resistor within the parallel combination, respectively.

The AC load consists of **20 resistors per phase** with a value of **150 Ω** for each individual resistor. The resistors used are of the *Ohmite* brand with part number *L225J150E*. They are rated for **225 W** and have a tolerance of *5%*. Four of these resistors are hard-wired to be always ON, while the rest remain connected to an in-series relay on an 8-channel relay module board. The two ends of this parallel branch are then terminated by panel mounted banana jacks for easy connection to other microgrid components.

The following schematic diagram shows an overview of the relay connections for a  single phase.

![AC-relay-setup](images/diagrams/AC-relay-setup.png)
 
 We can see that resistors R1-R16 have a connection to the relay modules RY1 & RY2. The relays are contained within this module and are connected in series with each individual resistor. The connections for the remaining two phases are also the same as the first.

 ## 8-Channel Relay Module Board
 The photo shown below is of one of the relay module boards. This module provides 8 independent channels with added input protection using opto-isolators. This serves to electrically isolate the low-voltage control logic circuitry from potentially high-voltage and high-current that is present on the relay contacts. This module uses 12-V rated relays while the driving logic operates on 5-V power, requiring the use of two power sources. The 12-V source is used to provide the current to the coil within the relay and activate the switch, while the 5-V source is used to provide an ON/OFF signal to the opto-isolator. 

 ![](images/photos/Relay-module-board.png)
 
 The following schematic diagram shows a single channel from the relay board. It should be noted that this module operates with an active LOW logic, where a low voltage input will turn ON the relay on that channel.
 
 ![](images/diagrams/Relay-module-single-channel.png)

The relay module requires an input signal for each individual channel. The input signal is a simple digital signal that can have a value of 0-V or 5-V. Since this module is setup for LOW logic operation, a 0-V input will turn on the relay on that channel. Looking at a single channel on the schematic, the input pin is in series with 2 diodes and a resistor. When the 0-V signal is applied to this pin, current sinks into the signal source from the 5-V power supply. This current activates the ON/OFF indicator LED as well as the LED within the opto-isolator. The opto-isolator is activated and turns on the transistor Q1. Doing so provides a path for current to flow from the 12-V power source through the relay coil, thus turning on that relay.

## Connection to Microcontroller
Due to the large amount of relays that are used, there are many input signals required from the Arduino microcontroller. Considering just the AC resistors, 48 input signals are required from the Arduino (16 per phase for 3-phase AC). While the Arduino Mega has enough digital I/O pins for the relays, it is desirable to reduce the required number of pins by including some interface between the Arduino and relays. For this reason, we use Serial-In Parallel-Out (SIPO) shift registers to interface the Arduino to the relay modules. The implementation of this interface is discussed in the [Shift Registers](Shift-Registers) page, which includes an overview of the operation of cascaded shift registers and the setup within the control system.