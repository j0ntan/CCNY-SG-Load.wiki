## Arduino Programming
The Arduino microcontroller is programmed using a subset of the C++ language. More specifically, it is a subset of the C++11 standard. Thus, many of the features in C++ carry over when programming an Arduino. One major component is Object Oriented Programming (OOP).

The object oriented paradigm allows us to model real-world objects and abstract ideas with a C++ class. For example, a keypad is a physical object that is used in certain situations. It has intrinsic properties, such as buttons, finite rows & columns, etc., and a user can perform certain actions with it, such as press a button, hold a button, release a pressed button, etc. With this description of the keypad, we can create a C++ interface that handles all these properties appropriately and according to our specifications. OOP allows a programmer to define the interface between classes so that the underlying hardware can perform according to our needs.

## Class Descriptions
This codebase uses several classes to model the hardware components and classes that process input data for controlling the load. These components (listed in alphabetical order) can be summarized as follows:

* **Collectors**: Base class for other collectors. These objects receive input from hardware sources and update the input sequence.
* **DC Relays**: Controls the activation of the DC relays on the load. Accepts an integer value (0-2) that corresponds to the number of relays that should be in the ON state.
* **Display**: Handles the installed LCD on the load. Accepts status messages from multiple sources in order to give the user feedback about the status of a running process.
* **dSPACE Collectors**: Group of collectors that receive input from dSPACE through an XBee connected to a Serial Port. Different collectors handle different modes of operation (Manual, Balanced, & Profile). The collectors process the dSPACE data and create the appropriate input string for the requested operation.
* **Encoder**: Accepts a set of valid tokens, uses them to change the state of the load relays, and stores these states until the next input causes another change. The tokens are also encoded to byte and integer values to feed to the AC and DC relays, respectively.
* **Keypad**: Handles the installed 4x4 keypad on the load. Detects button presses and button hold events, and also identifies which key was pressed.
* **Keypad Collector**: An object that takes input characters from the keypad and modifies the input sequence according to the chosen operation.
* **Parser**: Accepts a set of tokens that contains only legal characters, which are in the set {A-D, 0-9}. Parses these tokens to produce a load state. If the input contains some invalid sequence, for example A99D21B2, the parser produces an error message for the LCD.
* **Scanner**: Accepts an input sequence from the collectors and generates a corresponding set of tokens. For any invalid input character, such as ? or #, the scanner generates an INVALID token.
* **Serial Collector**: Collects input characters from an assigned Serial Port of the Arduino and generates an input sequence.
* **Serial Monitor**: Checks if serial data has been received from a connected laptop or other device through the Serial port.
* **Shift Registers**: Accepts a sequence of bytes that correspond to the chosen state of the load relays. This class controls the data input and clocking of the shift register for correct operation.
* **XBee**: The wireless XBee device is simply represented as a Serial device to the Arduino.