In this page you will find the steps to build & run the Arduino sketch for the Power Load.

## Requirements
* [git](https://git-scm.com/) - The version control system used for this project's code repository.
* [Arduino IDE](https://www.arduino.cc/en/Main/Software) - The Arduino sketch for the installed microcontroller is compiled and uploaded using the Arduino development environment, currently at **version 1.6.7**.
* [New LiquidCrystal](https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads/) - A 3rd-party LCD library, used to get better performance over the built-in `LCD` library. Current using **version 1.3.4** of this library.

## Build & Run
1. Clone this repo to the Arduino **sketches** directory. The default location of this directory is at `Documents\Arduino\sketches` on a Windows machine. Open a git bash terminal to the **sketches** directory and enter `git clone https://github.com/j0ntan/CCNY-SG-Load.git` to clone this repo.
2. Download and extract the [New LiquidCrystal](https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads/) source files. These files can be placed in the Arduino **libraries** directory or they can replace the built-in `LCD` library according to the [installation steps](https://bitbucket.org/fmalpartida/new-liquidcrystal/wiki/Home#!downloading-and-installation). For this project, the built-in library was replaced.
3. Load the `CCNY_Smart_Grid_Load.ino` sketch in the Arduino IDE. Make sure that the IDE has the correct port and board configurations and then upload (`Ctrl + U`) to the installed Arduino Mega device.
4. Apply the external power to the Arduino and observe the LCD to verify the sketch upload.

## Keypad input
An input sequence can be entered with the keypad to change the AC & DC load values. The AC load can be take a balanced or unbalanced state.
* For the current installation, the **AC load value ranges** within 0-16, while the **DC load value ranges** between 0-2.
* For an **AC balanced load**, the input sequence should be of the form `<val>(hold)`, where the desired load value is pressed and held for a short duration. For a two-digit load value, only the last digit should be held. Pressing the `ENTER` key is not needed for this input mode.
* For an **AC unbalanced load**, the input sequence should be of the form `<phase><val>[<phase><val>][<phase><val>][D<val>]#`. This sequence must contain at least one phase and its corresponding load value and must end with the `ENTER` key (`#`). The other two phases are optional (thus having the [ ] notation) and can be omitted if their values should remain the same. The DC value is also optional, and can be changed using `D` on the keypad. An **alternate form** for the input sequence is `<phase><phase>[<phase>]<val>[D<val>]#`. In this form, the adjacent phases will take the same load value.
* For the **DC load**, the input sequence can take the form of `D<val>#` or it can be included within the previously listed form.
* An input character can be **ERASED** by pressing the `BACKSPACE` key (`*`) in the middle of a sequence. The load can be **RESET** by **holding** the same `BACKSPACE` key. This will turn OFF all resistors for both AC & DC.
* An input sequence can be **CANCELLED** by holding the `ENTER` key. This will erase all of the input sequence and not change the state of the load.

## Hardware configuration
//TODO