An [XBee S1](https://www.digi.com/products/models/xb24-awi-001) device is used to wirelessly send serial input data to the Arduino and control the SG-Load. With this wireless transmission capability, an external device can take the role of the master controller of the SG-Load. At the Smart Grid Lab, a dSPACE controller is used to interface with the SG-Load through the pair of XBees. The **Sender** XBee connects to dSPACE and sends input commands to the Arduino. The **Receiver** XBee connects to the Arduino's Serial port and accepts user input that gets processed.

## Serial Transmission with AT Mode
The XBee device can operate under 2 modes for transmission, AT or API mode. In short, AT mode can be thought of as a "transparent serial link," where data is sent on one end and is received, unmodified, at the other end of the link. This allows for a simple communication link between two XBee devices. In contrast, the API mode relies on [data framing](http://docs.digi.com/display/RFKitsCommon/XBee+API+mode) and can be used for a more complex network setup. The SG-Load uses the simpler AT mode to link the Arduino to a dSPACE controller module.

## Connecting to dSPACE
The serial link to dSPACE is formed with the RS232 port, as noted [here](dSPACE#rs232-interface-for-xbee-module). The XBee uses the [USB adapter SHD17 by Elecfreaks](https://www.elecfreaks.com/estore/xbee-btbee-usb-adapter-shd17.html) to interface with the RS232 adapter on the dSPACE module. In addition to the serial link, the adapter connects to a nearby PC through USB to get power.

*Note: This adapter does not need a cross-connection to the RS232 adapter on the RX/TX pins, unlike most other RX/TX pairings. Thus, the TX pin on this adapter connects to the TX pin of the RS232 adapter, and like-wise for the RX pin.*

The Elecfreaks adapter can also be used to flash any XBee S1 device using the *XCTU* software. The **Sender** XBee that connects to dSPACE is configured as follows:
* Channel: 10
* PAN ID: 555
* Destination Address Low: ACDC
* 16-bit Source Address: 32
* Node Identifier: MGCC

## Connecting to Arduino
The XBee connecting to the Arduino uses the [XBee adapter by Adafruit](https://www.adafruit.com/product/126) to link to the Serial3 port. This port was chosen over the Serial port so that the XBee can always remain connected, even while re-programming the Arduino, which takes over the Serial port in the upload process.

This **Receiver** XBee is configured as follows:
* Channel: 10
* PAN ID: 555
* Destination Address Low: 32
* 16-bit Source Address: ACDC
* Node Identifier: Load emulator

## Connecting to PC (*optional*)
In addition to the **Sender** XBee, which is the main controller of the SG-Load, a user can also send input to the Arduino from a local PC. An adapter with USB connection can be used to form a serial link between a PC and XBee device.

This XBee must be configured to send to the **Receiver**, as follows:
* Channel: 10
* PAN ID: 555
* Destination Address Low: ACDC

### Sending Input Over Serial Terminal
After establishing a link to a PC, a serial terminal can be used to transmit input to the SG-Load. There are many serial terminal applications that can be used for this purpose. It is important to choose a terminal application that can transmit data with **no line endings**. In this document, we will consider the [HTerm](http://www.der-hammer.info/terminal/index.htm) application, which has this required feature.

The following [guide](https://support.atlona.com/hc/en-us/articles/115000858754-KB01177-How-to-use-Hterm-free-serial-program-) shows how to connect a device to the terminal application. On step 6, we can see 3 sections highlighted in the included picture. For the "Send on enter" option, we must choose "None", so that our input will be transmitted without a newline or carriage return line ending. This is needed because the Arduino was not programmed to process the line endings.

## XBee Configuration with XCTU
Prior to installing an XBee in the SG-Load, it should be configured with [XCTU](https://www.digi.com/products/xbee-rf-solutions/xctu-software/xctu) (*currently using version 6.2.0*). This software is used to control the data flow and set up the network of XBees. The following steps show how to connect an XBee device and set its configuration on a Windows machine.

1. Connect the XBee to a USB adapter and link it to the host computer via USB. Ensure that adapter drivers are installed, the device is detected, and find the [port ID](https://en.wikipedia.org/wiki/Serial_port#Hardware_abstraction). The "Device Manager" on Windows will identify any devices that have been detected. ![](images/screenshots/windows-com-port.png)
2. Run the XCTU application.
3. Add the XBee to the application's list of devices. This can be done manually (**Add devices**) if you know the XBee serial interface settings (default is 9600 baud @ [8-N-1](https://en.wikipedia.org/wiki/8-N-1)) or you can scan for available devices (**Discover devices**) if you are not sure of the XBee serial configuration.\
   ![](images/screenshots/xctu-add-device.png)\
   Refer to the [XCTU documentation](http://docs.digi.com/display/XCTU/Add+radio+modules) for further details.
4. Now we can change the settings for the connected XBee and write those settings to the XBee. As an alternative, we can load a configuration profile (e.g. *MGCC-AT.xml*), found under `utils/XCTU-files/profiles`. This will load the latest firmware/config settings unto the connected device as was written to that profile.\
   ![](images/screenshots/xctu-load-config.png)