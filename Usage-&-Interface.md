The SG-Load takes input from several sources and stores the input as a string of characters. The user can modify this string according to the desired state of the load relays. The input sequence must be in a certain order so that it can be parsed correctly by the Arduino.

## Valid Input Format
The desired load state requires a corresponding valid input sequence. The requirements are set according to a simple, intuitive rule set that allows some flexibility in the expression. Any error with interpreting the user input will be indicated on the display.

### notation
In describing an input sequence, the following notation will be used:
* *phase* & *val* are keywords that represent a character in the set of legal characters `{A, B, C, D}` & `{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}`, respectively. Although DC does not have a phase angle, we let the character `D` correspond with the state of the DC relays and group it with the three-phase AC characters for simplicity.
* `<>` contain a keyword and represents an element from the set of legal characters, according to the enclosed keyword. For example, the following keywords can represent the matched input sequence:
    * `<phase><value>` matches to `A1`
    * `<phase><phase><value>` matches to `AB4`
    * `<phase><value><value>` matches to `A13`
* `[]` contain optional characters for that sequence. For example, the keyword set `<phase><value>[<value>]` can match to `B12` or `B1`, where the second *value* can be omitted in the sequence referred to by that keyword set.

### Syntax
The following simple rules apply to an input sequence from any input source. A violation of these rules will cancel that current sequence and the user will be notified with a corresponding error message so that the user can retry the sequence correctly.
* For the current installation, the value for an AC phase must have an upper bound of **16** (`<phase><value>[<value>]`), while the DC value is bounded by **2** (`D<value>`). An input sequence of `A6`, `A16`, or `D1` is good, but `A20` or `D4` will result in an error.
* One or more phases must precede a value (`<phase>[<phase>][<phase>]<value>[<value>]`). For example, `AC4` will switch ON four of the relays for phase A and C, regardless of their previous configuration. An input of `2B` violates this rule and is an error.
* Any phases in an input sequence must be in alphabetical order. For example, `AB4C6D0` is a valid sequence, while `AC4B6D0` is an error. For the latter case, an alternative expression is `A4B6C4D0`.

## Keypad Input
The 4x4 keypad that is installed contains the set of legal characters used in an input sequence expression, in addition to the `#` and `*` keys. In order to use the keypad to activate an input sequence, the user must enter in the desired sequence followed by the **ENTER** key, `#`. In the case that the user accidentally presses the wrong key, the **BACKSPACE** key, `*`, can be used to erase the last character.

### special functions
Some of the keys have an alternate function when that key is held for a short duration. The numerical keys can be used to quickly put the AC terminals in a balanced load state. For example, holding the `6` key is equivalent to the input sequence `ABC6#`, which will switch ON 6 relays for each phase on the AC terminals.

The following table summarizes the main function and alternate function for each key.

Key | main function | alternate function (briefly hold key)
--- | --- | ---
`0`-`9` | add number to input sequence  | set balanced AC load state
`A`-`D` | add character to input sequence | N/A
`*` | **BACKSPACE**; remove last character in sequence | **CANCEL** the current input sequence or **RESET** the load if the input sequence is empty
`#` | **ENTER**; end current sequence and activate new load state | N/A

## Serial Interface (*XBee/Serial Port*)
In addition to the keypad, a wired or wireless serial connection can be used to send input to & control the SG-Load. This allows monitoring & controlling multiple components of the microgrid on a single computer designated as the Microgrid Central Controller (MGCC). The serial connection can be in the form of a USB link or a wireless *XBee 802.15.4 S1* module.

### Common requirements
Both interfaces use a serial terminal program on the MGCC to send input. Several serial terminal programs are available on the Internet, but the following features are required:

* **input buffer** - The buffer allows the user to adjust the input before sending. It will also send the entire input as a short burst of input data. Without the buffer, the terminal may send each single input character as it is typed and the Arduino will see this as several input attempts of one-character sequences, which is processed as an error.
* **no line endings** - The terminal may automatically append an OS-dependant line ending (`\n` or `\r\n`) and those characters, which are not in the set of legal characters, will result in an invalid input sequence. The program should be set for *no line endings*.

In addition to the above requirements, both serial interfaces are configured for **8 data bits, no parity, and 1 stop bit**. The baud rate will differ.

Lastly, the following requirements apply to any input sent over either serial interface:

* **syntax** - The input must have the [syntax](Usage-&-Interface.md#Syntax) for a valid input.
* **uppercase** - All letters must be in uppercase, according to the set of legal characters.

### Send input over XBee
In order to link the Sender XBee with the Receiver, an adaptor is required to connect the Sender to the MGCC and the serial interface of the Sender must be properly configured. Further details on the adaptor and the Sender configurations can be found in the [XBee page](XBee.md).

After linking the Sender to the MGCC, a serial terminal program can be used to transmit input. The baud rate for this interface should be set to **9600 baud**.

### Send input over serial port
The Serial port on the Arduino can accept input from the MGCC through a USB connection. A serial terminal program can be used to send input through this link. The Arduino IDE has a Serial Monitor that can be used, or a third-party serial terminal program can be used to send input. The baud rate for this interface should be set to **19200 baud**

## dSPACE Input
The dSPACE platform uses the Control Desk software to operate the Controller Board and interface with other components of the microgrid. dSPACE can use one of its serial ports to connect to an XBee and control the SG-Load. The details for the Controller Board and its connections to the MGCC or SG-Load can be found in the [dSPACE page](dSPACE.md).

dSPACE can send an input sequence one character at a time. Ending the transmission signals the end of that sequence. A dSPACe transmission requires adjusting two registers, a TX register and a VALUE register. The VALUE register defines what data value will be transmitted. The TX register triggers the Controller Board to begin or end a transmission. Thus, sending an input sequence with dSPACE requires the following steps:

1. Set the VALUE register to the first *Input Modifier* value (see below)
2. Begin transmitting by setting the TX registers to a non-zero value
3. Change the VALUE register to the next *Input Modifier* value
4. Repeat step 3 until end of sequence is reached
5. End transmission (and input sequence) by setting TX register to zero

VALUE number | Input Modifier
--- | ---
`0`-`16` | add {**VALUE number**} to input sequence
`17`-`20` | add phase to input sequence; `17` and `20` correspond to `A` and `D`, respectively
`21` | **CANCEL** current input sequence
`22` | **BACKSPACE**; remove last input character
`23` | **RESET** the load; equivalent to `ABCD0`
`29`-`45` | balanced load; set input sequence to  `ABC{Value number - 29}`

It is important to end the dSPACE transmission (step 5 from above), otherwise the Arduino will be stuck waiting for more input.

## Load Profile Activation
A load profile from the SD card can be activated by transmitting a specific value  using dSPACE. This value corresponds to the sequential number in the filename of the profile. A load profile is activated with the following steps:

1. Choose a load profile to open (e.g., “`PRFL005.txt`”)
2. Add **46** to the number that is in the filename (46 + 5 = 51)
3. Set the dSPACE VALUE register to the number found previously
4. Set the TX register to 1 to begin transmission
5. After a short duration of about a second, set the TX register back to 0 to stop the transmission.

This cues the Arduino to  open that file on the SD card and activate the profile, or give an error message if the file isn’t found.

For more background information about a load profile or steps to create them, see the [Load Profile Mode](Load-Profile-Mode) page.