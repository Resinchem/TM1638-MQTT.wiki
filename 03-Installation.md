### Please follow these steps carefully for a successful install.
Currently, the install is a very manual process.  It may be simplified in later versions.

#### Requirements
* Properly installed Arduino IDE (or other software like PlatformIO that can load, compile and flash a .ino sketch file).
* An ESP8266-based development board. I recommend the [Wemos D1 Mini](https://amzn.to/3MkOrA5).  ESP32 boards should work, but you will need to update the libraries in the main .ino file.  Honestly, an ESP32 is overkill for this project.
* A USB-to-micro USB cable

You can download the Arduino IDE for free from the [Arduino Web Site](https://www.arduino.cc/en/software).  Please see the information on that site if you need help with installation or basic use.  This document assumes you have basic knowledge of using the IDE, including adding libraries, using the board manager, etc.
#### Installation steps
1. Download the latest release from this repository.  Unzip and copy the .ino and two .h files to your Arduino sketch location.
2. If your install does not already have the ESP8266 board support installed, install via the Arduino --> Preferences --> Additional Board Manager.  If you need assistance with this step, see the instructions on [this page](https://arduino-esp8266.readthedocs.io/en/latest/installing.html).
3. **You must now edit the Credentials.h and Settings.h file.**  This is specific for your particular enviroment and contains info like your wifi settings, optional MQTT broker log in and a local hotspot when WiFi isn't avilable.  See the Settings and Credentials page for full details on each line of these files.  You can edit these files in the IDE after opening the main .ino file, or via any text editor.
4. Assure you have installed all required libraries if they are not already installed in your environment.  The application requires the following libraries:
* TM1638Plus
* ESP8266WiFi
* ESP8266mDNS
* ESP8266WebServer
* WiFiUdp
* ArduinoOTA
* FS.h
* PubSubClient 

Install any missing libraries via the Library Manager

5. Connect your Wemos D1 Mini (or other board) to the computer via USB cable.  Assure you have selected the proper board and COM port via the tools menu.  Verify the sketch.

6. If no errors occur, you are ready to upload the sketch to your board.  Once the upload completes and the board is reset, you will need to determine the IP address on your network.  This can be done via either your router, or by using the Arduino IDE and looking under Tools->Ports for the OTA_HOSTNAME you defined in Settings.  The port, if found, will also list the IP address of the controller.  Just note the IP address as you will need it for OTA updates or to remotely reboot the board.

At this point, you can disconnect the controller from the computer, connect to the TM1638 if you haven't already done so, and move to any other location as long as the controller can receive and adequate WiFi signal on the same 2.4GHz SSID as your device for OTA updates or to receive MQTT commands.  You can power the controller using the USB port on the ESP board or via any other 5V DC power source that can supply at least 2 amps.  Any future uploads to the code can be performed over-the-air (See OTA Updates for more info).

The controller should be fully operational at this point.