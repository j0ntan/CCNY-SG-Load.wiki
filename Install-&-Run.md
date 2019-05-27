## Requirements
The following components are needed to compile and upload the Arduino sketch:
* [Arduino IDE](https://www.arduino.cc/en/Main/Software) - The Arduino sketch for the installed microcontroller is compiled and uploaded using the Arduino development environment, currently at **version 1.8.9**.
* [New LiquidCrystal](https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads/) - A 3rd-party LCD library, used to get better performance over the built-in `LCD` library. *Using the built-in* `LCD` *library may still work but has not been tested.* Currently using **version 1.5.1** of this library.

This project uses [git](https://git-scm.com/) as the version control system. While git is not required to program the microcontroller, it is needed to update & make changes to this repository.

## Installation
1. Get the project code into the Arduino **sketches** directory:
    *  You can clone this repo if using git. Open a git bash terminal to the **sketches** directory and enter `git clone https://github.com/j0ntan/CCNY-SG-Load.git` to clone this repo.
    * You can [download](https://github.com/j0ntan/CCNY-SG-Load/archive/master.zip) a zip archive of the repo files and extract to the **sketches** directory. Note that the contents should be placed in a sub-directory within the **sketches** directory.
2. Download and extract the [New LiquidCrystal](https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads/) source files. These files can be placed in the Arduino **libraries** directory or they can replace the built-in `LCD` library according to the [installation steps](https://bitbucket.org/fmalpartida/new-liquidcrystal/wiki/Home#!downloading-and-installation). For this project, the built-in library was replaced.


## Build & Run
1. Load the `CCNY_Smart_Grid_Load.ino` sketch into the Arduino IDE.
2. Verify that the IDE has the right configuration (Tools menu). Connect the Arduino device and select the port for the device. Set the board type to **Arduino Mega 2560**.
3. Compile & upload (`Ctrl + U`) to the Arduino device.
4. Disconnect the Arduino and apply external power to it. Observe the front-panel display to verify the sketch upload.