The SG-Load has a separate set of resistors for loading a DC power source. These resistors are manufactured by *Ohmite*, each having a value of *225 Ω*. The following image shows two of these resistors installed in the SG-Load.

![](images/photos/DC-resistor.png)

The resistors used for DC loading are connected in a way similar to the resistors in the [3-phase setup](Relays-AC#arrangement-of-relays). There are a total of 6 resistors used, with 4 of them being hard-wired and 2 having an in-series relay that is controlled directly by the Arduino digital input/output (I/O) pins. The input side of the relay was connected directly to the Arduino, through **pins 22 & 23**. The following schematic diagram shows the connections between the DC resistors and relays.

![](images/diagrams/DC-relay-setup.png)

## Solid State Relay module
The DC load resistors uses solid state relays (SSR) instead of the electromechanical type used for the AC load. The SSR used is the *D5D07 series*, manufactured by *Crydom*. The two modules installed in the SG-Load can be seen below.

![](images/photos/SSR.png)

According to the block diagram for this device, shown below for convenience, this relay does provide some protection between the low-power input side and high-power output side. An opto-isolator is used to interface the control circuit block to the trigger circuit block.

![](images/diagrams/SSR-block-diagram.png)

Considering the input requirements, this device provides an input current vs voltage curve, show below, that can be used to check the compatibility with the Arduino as the driver. We can see that for a typical 5-V digital input signal from the Arduino, the SSR requires about 10 mA of input current. Given that the Arduino can provide up to 40 mA on its digital output pins, the SSR can be safely driven by the 0-V/5-V digital output of the Arduino.

![](images/diagrams/SSR-VI-curve.png)