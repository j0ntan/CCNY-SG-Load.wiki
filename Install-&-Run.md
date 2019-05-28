## Requirements
The following components are needed to compile and upload the Arduino sketch:
* [Arduino IDE](https://www.arduino.cc/en/Main/Software) - The Arduino sketch for the installed microcontroller is compiled and uploaded using the Arduino development environment, currently at **version 1.8.9**.
* [New LiquidCrystal](https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads/) - A 3rd-party LCD library, used to get better performance over the built-in `LCD` library. *Using the built-in* `LCD` *library may still work but has not been tested.* Currently using **version 1.5.1** of this library.

This project uses [git](https://git-scm.com/) as the version control system. While git is not required to program the microcontroller, it is needed to update & make changes to this repository.

## Installation
1. Get the project code into the Arduino **sketchbook location** directory. The default location of this directory on a Windows 10 machine is `{YourUserName}\Documents\Arduino`. This location can be found, or modified, in the Arduino IDE preferences. The code can be obtained two ways:
    *  You can clone this repo if using git. Open a terminal to the **sketchbook location** directory and enter `git clone https://github.com/j0ntan/CCNY-SG-Load.git` to clone this repo.
    * You can [download](https://github.com/j0ntan/CCNY-SG-Load/archive/master.zip) a zip archive of the repo files to a temporary location. Then unzip the archive and extract the files to the **sketchbook location** directory. This will copy a directory named `CCNY-SG-Load-master`, which contains the project files, to that directory. The zip file may deleted afterwards.
2. Download and extract the latest version of the [New LiquidCrystal](https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads/) source files. These files can be placed in the Arduino **libraries** directory or they can replace the built-in `LCD` library according to the [installation steps](https://bitbucket.org/fmalpartida/new-liquidcrystal/wiki/Home#!downloading-and-installation). For this project, the files were placed in the **libraries** directory, which is under `{YourUserName}\Documents\Arduino\libraries` in a Windows 10 machine.

## Build & Run
1. Start up the Arduino IDE and open the  `CCNY_Smart_Grid_Load.ino` sketch. It can be found in the `CCNY_Smart_Grid_Load` directory within the main project directory.
2. The **Board** type must be set in the **Tools** menu. Select the option for an **Arduino Mega 2560** board. *Note that the available options may have a slightly different wording. Choose the option that best indicates a board type that uses the 2560 chip.*
3. The **Port** must also be set in the **Tools** menu. Plug in the Arduino board with a USB cable. Once the computer has detected the board, the port may be selected in the IDE.
4. While the board is still plugged in, compile & upload (`Ctrl + U`) the sketch to the Arduino device.
5. Disconnect the Arduino and apply external power to it. Observe the front-panel display to verify the sketch upload.