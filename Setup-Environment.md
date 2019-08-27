# Visual Studio Code
I prefer to use [Visual Studio Code](https://code.visualstudio.com) over the Arduino IDE for development. Extensions provide the build & upload capabilities of the Arduino IDE, as well as additional features for a better workflow. The following extensions should be installed:

* [Arduino](https://marketplace.visualstudio.com/items?itemName=vsciot-vscode.vscode-arduino) - Used to compile & upload the code to the Arduino device. The Arduino IDE must be installed before you can use this extension.
* [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) - This extension provides syntax highlighting & IntelliSense. It is installed by default alongside the Arduino extension.

The following extensions are also recommended:

* [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)
* [Markdown Preview Github Styling](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-preview-github-styles)
* [Todo+](https://marketplace.visualstudio.com/items?itemName=fabiospampinato.vscode-todo-plus)

With the extensions installed and the editor opened to the repository root directory, we can now begin a more detailed configuration.

## Arduino settings
Initialize the workspace by:
1. Pressing `F1` and entering `Arduino: Initialize`.
2. Select the sketch in the `CCNY_Smart_Grid_Load` directory
3. Select the `Mega 2560` board

We can have additional settings by editing the `arduino.json` file inside the `.vscode` directory.
* Set the output variable to "build" by adding `"output": "build"`. The output directory will be used to compile the sketch and reuse any previously compiled files. This step is optional, but recommended.
* Set the serial port by adding `"port": "COM3"`, but change `COM3` to your port ID for the Arduino. This can also be set by plugging in the Arduino, pressing `F1` and entering `Arduino: Select serial port`.

## C++/IntelliSense settings
The IntelliSense engine can be configured by modifying the  `c_cpp_properties.json` file inside the `.vscode` directory. My configuration is as follows:

```JSON
{
    "env": {
        "ARDUINOLIBRARIESPATH": "path/to/3rd-party-libraries",
        "ARDUINOINSTALLATIONPATH": "path/to/installation",
        "ArduinoCompilerPath": "${ARDUINOINSTALLATIONPATH}/hardware/tools/avr/bin/avr-g++.exe",
        "ArduinoCoreIncludePath": "${ARDUINOINSTALLATIONPATH}/hardware/arduino/avr/cores/arduino",
        "ArduinoMegaIncludePath": "${ARDUINOINSTALLATIONPATH}/hardware/arduino/avr/variants/mega",
        "ArduinoLibrariesIncludePath": [
            "${ARDUINOINSTALLATIONPATH}/hardware/arduino/avr/libraries/SPI/src",
            "${ARDUINOINSTALLATIONPATH}/libraries/SD/src",
            "${ARDUINOLIBRARIESPATH}/NewLiquidCrystal_lib"
        ],
        "SG-LoadIncludePath": "${workspaceFolder}/CCNY_Smart_Grid_Load/include/**"
    },
    "configurations": [
        {
            "name": "ArduinoIntelliSense",
            "includePath": [
                "${ArduinoCoreIncludePath}",
                "${ArduinoMegaIncludePath}",
                "${ArduinoLibrariesIncludePath}",
                "${SG-LoadIncludePath}"
            ],
            "compilerPath": "${ArduinoCompilerPath}",
            "intelliSenseMode": "gcc-x64",
            "cppStandard": "c++11",
            "defines": [
                "ARDUINO=10805",
                "UBRRH"
            ]
        }
    ],
    "version": 4
}
```

Set the paths for the `"ARDUINOINSTALLATIONPATH"` and `"ARDUINOLIBRARIESPATH"` variables, which refer to the locations of the Arduino IDE directory and of the 3rd-party Arduino libraries directory (your *Arduino sketchbook location*) in your machine, respectively. A Windows machine will likely have the default paths of `"C:/Program Files (x86)/Arduino"` and `"C:/Users/YourUserName/Documents/Arduino/libraries"`.

In addition, if you are a using a Linux machine then you should remove the *.exe* file extension for the `"ArduinoCompilerPath"` variable.

This configuration should allow the C++ extension to find all the included files and provide navigation features. More details on how to set this configuration file can be found in the vscode [documentation](https://github.com/Microsoft/vscode-cpptools/blob/master/Documentation/LanguageServer/c_cpp_properties.json.md).

## Visual Studio Code settings
A few additional settings can be added to the `settings.json` config file inside the `.vscode` directory, or create it if not found. Add to or modify these settings according to your preference. While editing these settings, hovering over the setting name and/or value may give a brief description of that setting/value.

```JSON
{
    "arduino.logLevel": "verbose",
    "breadcrumbs.enabled": true,
    "C_Cpp.intelliSenseEngineFallback": "Disabled",
    "editor.formatOnType": true,
    "editor.formatOnSave": true,
    "editor.cursorStyle": "block",
    "editor.rulers": [
        80
    ],
    "editor.tabCompletion": "on",
    "editor.wordWrap": "bounded",
    "editor.wrappingIndent": "indent",
    "files.exclude": {
        "**/.git": true,
        "build": true,
        "cmake-build-debug": true,
        ".idea": true
    }
}
```

# CLion
The CLion IDE works with CMake, which allows for an easier setup when working with the chosen testing framework and all the testing files. There are many configurations we can make to the IDE, but a lot of them are personal preference. The main configuration needed is to set up the toolchain for building the project files.

## Windows toolchain
Although CLion may work with several environments, I have chosen to use the [MinGW-w64](https://en.wikipedia.org/wiki/MinGW#MinGW-w64) set of tools. There are [several packages](https://mingw-w64.org/doku.php/download) available for Windows, but I've chosen MSYS2 because it has a recent version of GCC and seems to update frequently. Follow the installation instructions on the [MSYS2 home page](http://www.msys2.org). After the core packages have been updated, install all the necessary build tools by running `pacman -S mingw-w64-x86_64-toolchain`. This will ask you to select a package from the group; press Enter to install all by default. Now we can configure the CLion toolchain by following the [JetBrains guide](https://www.jetbrains.com/help/clion/quick-tutorial-on-configuring-clion-on-windows.html#MinGW), starting with step 3. If CLion cannot find the tools after selecting the MinGW Environment, you can browse and select the installation path (`C:\msys64\mingw64` on my machine) in the text field next to the Environment menu.

#### Using Cygwin
Alternatively, you can use the [Cygwin](https://cygwin.com/index.html) toolchain. Follow the [JetBrains guide](https://www.jetbrains.com/help/clion/quick-tutorial-on-configuring-clion-on-windows.html#Cygwin) for installing Cygwin and the required packages. Although this may be easier *(in my opinion)* to set up , I wouldn't recommend it due to following the issues encountered while using it:

* When reloading the CMake project, a Windows machine may present a warning message regarding `WIN32` not being defined. Several attempts failed at resolving this warning, including following the solutions provided in the message itself. Therefore, we can just ignore this message for now as it does not seem to affect the build process.
* Although CLion does detect pthread support with Cygwin, some of the tests fail to run correctly. Therefore, we can disable pthread by adding the `-Dgtest_disable_pthreads=ON` CMake option in the settings (*Settings -> Build, Execution, Deployment -> CMake*).

These issues are not present when using the MinGW-w64 toolchain.

## Linux toolchain
Ensure that the following tools are installed in your machine:
* g++ (*4.8.1 or later*)
* make
* gdb
* cmake (*3.8 or later*)

Point CLion to these tools by adding their paths in the Toolchains sub-menu within the CLion settings. The default location for these tools should be under `/usr/bin/{name}`, for example `/usr/bin/cmake` for the CMake tool.