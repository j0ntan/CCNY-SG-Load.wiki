The SG-Load can be automated to follow a [load profile](https://en.wikipedia.org/wiki/Load_profile) curve. These curves characterize the average power consumption of a load over some periodic time. A single load may have several load curves that reflect the change in consumption throughout a year, as seasonal changes drive several forms of power use.

A load profile may be approximated using the discrete steps of resistive loading at the SG-Load terminals. Given that load curves are usually in terms of power consumed (kilowatts or megawatts) and the use of resistors in the SG-Load, there must be a conversion step (power-to-resistance) to create a load profile that the SG-Load can run. This step must include the load's nominal voltage and the power equation of a resistive load, P = V*V / R.

## Create a Load Profile
A load profile can be saved as a text file and stored in the SD card that is installed with the Arduino. Multiple profiles can be saved and the user can choose one to run as needed. A load profile consists of a sequence of load states, along with a duration for each state. A load state defines the number of resistors to be switched ON per phase.

In addition, the load profile can have comment lines to allow the user a space to write a description or other relevant information about the profile. 

A load state is created by including three integer numbers separated by a comma. These **first three numbers** represent the **number of AC relays** the user wants to be switched ON for the A-, B-, and C-phase, respectively. A **fourth** number is added to represent the **duration**, in **milliseconds**, to keep that state before moving on to the next load state on the next line. Consider the following example:

    // This line is a comment.
    // Details for this profile can go here.
    0, 0, 0, 3000
    // Another comment.
    10, 11, 12, 500
    16, 16, 16, 1000

The first, second and fourth lines are comment lines. They begin with a double slash, like in a C program. These lines are ignored by the Arduino and can be used to provide any details or context as necessary.

The third line contains a load state where each phase has zero relays turned ON. This state is held for 3000 ms before moving to the next state on the fifth line. That line requires that Phase A has 10 relays ON, Phase B has 11 relays ON, and Phase C has 12 relays ON for a duration of half a second. Finally, the last line turns ON all relays for 1 second and the load profile ends.

After completion, the Arduino goes back to its normal operation, where it can take input from the usual input sources or activate another load profile, as the user desires.

The profile can be saved unto the SD card as a simple text file with the filename `PRFL***.txt`, where `***` is replaced by a three digit number, with leading zeros if necessary. For example, the following names are OK: `PRFL000.txt`, `PRFL013.txt`, `PRFL101.txt`.

Running a load profile on the SG-Load is described in [Load Profile Activation](Usage-&-Interface.md#Load-Profile-Activation).