The 4x4 keypad provides an easy-to-use interface for quick experimentation with the SG-Load. It allows the user to input a sequence that corresponds to the desired state of the relay switches, which translates to the amount of desired loading. This keypad is composed of a set of switches whose terminals can be interfaced with a microcontroller to determine when a button was pressed or released. Through the Arduino programming, the keypad provides some useful ways to quickly change the state of the load with a quick RESET function, quick balanced input function, and input editing function.

## Button Press & Switching Mechanics
Each individual key is simply a *momentary push button switch* with two terminals. This type of keypad has inter-connected switch terminals and provides 8 pins for keypress detection. The 8 pins can be grouped as 4 row pins and 4 column pins, similar to a 2-D array. Each key, when pressed, will connect a row pin to a column pin, as can be observed below.

![](images/diagrams/4x4-matrix-keypad.png)

## Method for Detecting a Button Press with Arduino
From the above diagram, we can see that buttons on the same row or on the same column will share a common terminal.This presents a small challenge in detecting which key was pressed. When using a single push button switch, a press is usually detected using the configuration shown in the figure below. One terminal is always connected to circuit Ground, while the other terminal is connected to a voltage source, 5-V in this case, through a pull-up resistor. A microcontroller can read the *HIGH* or *LOW* state of this terminal using an input pin. While the button is not pressed, the state of the input pin is HIGH. Once the button is pushed, the input pin gets shorted to Ground and the state changes to LOW. The microcontroller can detect this change and know exactly when the button was pushed.

![](images/diagrams/Switch-pull-up.png)

This method cannot be used with our 4x4 keypad, because of the shared connection between keys on the same row or column. To see this, consider a single row of keys as shown in the figure below, where the keys are labeled 1-4 and Ground connections and a pull up resistor is added. Pressing a single key will short the input pin to Ground, similar to the pull-up configuration of the single switch. But looking at the diagram, we can see that if more than one row buttons are pressed simultaneously we will still see the same short to Ground at the input pin. There is no way to tell which button caused the short to Ground, thus we cannot tell which buttons were pressed. We can only determine that one or more buttons were pressed on a given row. This means that we must use a slightly different approach to detect which button was pressed.

![](images/diagrams/Keypress-detection-fail.png)

In order to overcome this issue, we must use the Arduino programming to detect which button was pressed. This implementation is done in 3 steps as follows:

1. The Arduino continuously polls each row pin (R1-R4) and detects if it has been pulled LOW.
2. The Arduino toggles each column pin (C1-C4) on that row from LOW to HIGH and rereads the row pin, looking for a change to HIGH state.
3. This state change indicates a button press on that detected row and toggled column. This result is recorded in a 4x4 Boolean array and the column pin is toggled back LOW. This procedure continues until all all keys are depressed.

With this procedure we can detect exactly which buttons were pressed, even if multiple buttons are pressed simultaneously.