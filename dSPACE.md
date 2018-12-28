The **dSPACE CLP1104** module is used as the master controller for the load emulator and other components of the larger DC microgrid. It is used to control and monitor these components under different microgrid experiments.

The interface to the Arduino consists of a wireless XBee device and an RS232 adapter. The adapter is needed for compatibility with the XBee module. The dSPACE module can control the SG-Load similar to how the keypad is used, i.e. any input sequence can be entered or commands like **RESET**, etc., can be used.

In addition, the dSPACE can also initiate a **Load Profile** mode, where the SG-Load follows a user-defined load profile that is read from a text file in an SD card.

## RS232 Interface for XBee Module
The dSPACE module can interface with other devices through several I/O ports. These ports connect the module to other equipment that are usually in an industrial environment. This necessitates that the connections be robust and reliable, thus protocols like RS232 and RS485 are typically used. This is incompatible with the UART serial protocol that the XBee uses, and so an adapter is required.

The RS232 connection uses a differential signal to communicate in order to reduce any noise that is coupled to the physical link. This dSPACE module uses a ±6V signal at the RS232 port, which doesn’t match the 0-3.3V signal used by the XBee device. The adapter is used to condition the input and output signals that are used for serial communication. With this adapter, a typical configuration for serial communication can be used; the RS232 port is configured at 9600 baud with 8 data bits, 1 stop bit, and no parity bit.

*Note: The RS232 converter MUST be powered by an external 5V to function properly. Without a VCC connection, the power LED **does** light up but we cannot assume that the dSPACE I/O connections are sufficient to supply power for the converter IC.\
The nearest 5V power source is available on one of the other unused adjacent I/O ports. A more proper power source has not been set up yet, so we are using the adjacent port to power this converter.*

## Command Set & Transmission with Control Desk
With the XBee connected, the dSPACE module can transmit and receive data with the Arduino load controller. The dSPACE software, Control Desk, allows the user to control the data flow through a graphical block interface. This interface allows the user to select a decimal number and its byte equivalent will be sent through the XBee. Thus we can map a set of numbers to the functions available in the Arduino controller.

A part of the command set is chosen to function in a similar way to the keypad interface for simplicity. A valid input sequence can be formed using a small set of alphanumeric characters. Each of these elements can be mapped to a certain byte that dSPACE can transmit. Other functions available with the keypad (**BACKSPACE**, balanced loading, etc.) are also mapped to a byte value.

The decimal values that are reserved for these commands is summarized below. Once the user begins to send commands, the Arduino will read these commands and update the input sequence or perform the chosen function. When the user is done sending data and turns OFF the dSPACE output, the Arduino will process the input sequence as if it was entered manually through the keypad interface.

* {0-20} - *sends the numerical value to be added to the input sequence*
* 21 - `CANCEL` *the current input sequence*
* 22 - `BACKSPACE` *to remove the last character of the input sequence*
* 23 - `RESET` *the load to the initial state*
* {29-45} - *set a balanced load; corresponds to setting the input sequence as **ABCn**, where **n** = number transmitted - 29*

## Load Profile Mode
In addition to the usual control available with the keypad interface, the Arduino controller also has a Load Profile Mode where the load states are automated by taking a set of states that are read from a text file on an SD card connected to the Arduino. This allows a user to control the state of the load over a period of time in a more sophisticated experiment. Multiple profiles can be saved and chosen from a set of text files containing the different profiles.

The load profiles can be created and stored as simple text files. A load profile consists of a sequence of load states with each state having a corresponding duration. In addition, the load profile can have comment lines to allow the user a space to write a description or other relevant information about the profile. The comment lines will be ignored and the lines containing load states will be executed in sequence. The load state lines are created by including four integer numbers separated by a comma. The first three numbers represent the number of AC relays the user desires to be on, with one number per phase in ABC order. The last number represents the duration, in milliseconds, to keep that state before moving to the next load state line. Consider the following example:

    // This is a comment line.
    0, 0, 0, 3000
    10, 11, 12, 500
    16, 16, 16, 1000

The first line is a comment line, which begins with a double slash, similar to a C program. The second line is a load state line, where each phase has zero relays turned ON. This state is held for 3000 ms, or 3 seconds, before moving to the next state. The next line defines a load state where Phase A has 10 relays ON, Phase B has 11 relays ON, and Phase C has 12 relays ON. This state is held for half a second. Finally, the last line turns ON all relays for 1 second and ends this load profile. After completion, the Arduino goes back to its normal operation, where it can take input from the usual input sources or activate another load profile, as the user desires.

After completing the lines of the load profile, the profile can be saved as a simple text file with the filename `PRFL***.txt`, where `***` is replaced by a sequential three digit number. Continuing with the set of commands given previously, load profiles are activated by transmitting the decimal value 46 and beyond. The number 46 corresponds to `PRFL000.txt`, and adding on to 46 will select the following profiles according to the added offset, i.e. the value 54 will select `PRFL008.txt`.

This naming scheme allows for easy storage and access to many different profiles on a single SD card. The sequential number in the filename is also mapped to a unique byte that can be sent by dSPACE to activate that profile. Thus, a user may activate a load profile with the following steps:

1. Choose a load profile to open. For example, we’ll choose file “PRFL005.txt” to open. This corresponds to the byte value of 51 (46+5).
2. We set the TX Num value in the Control Desk software to our chosen byte value.
3. We set the TX Bytes value to 1 in order to begin transmission.
4. After a short duration of about a second, we set the TX Bytes value back to 0 to stop sending data. This cues the Arduino to process the data it received, which in this example is the byte value for 51. The Arduino then attempts to open that file on the SD card and activate the profile, or an error message is given if the file isn’t found.