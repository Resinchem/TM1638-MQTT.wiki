**Please read the following carefully for a successful installation**

The intial setup and process is still a bit manual at this point, as this project is still very much a work-progress.

## Settings and Credentials

These two files (Settings.h and Credentials.h) must be updated to match your environment prior to uploading the sketch to your ESP8266 board.  Nearly all user-configurable options are available here, so there should be no need to modify the main .ino file unless you wish to substantially change the functionality or expand the features.  These are provided as separate files so that future updates to the primary .ino file do not overwrite these options and require re-entry on each new version.  **Note however that it is possible that updated settings and credential files may be released when new features are released, forcing you to overwrite your current files.**  For this reason, it is recommended that you make backup copies of these two files outside of your sketch folder once you have updated them.  You will then have a record of the settings should they need to be reapplied on a future update.

### Credential.h
This file holds your login information and other settings that are unique to your environment and that you will want to keep private.  They are generally self-explanatory, but are describe here anyway:
 DEFINE VALUE | DESCRIPTION
 -------------------|---------
 ```SID "your-wifi-ssid"```|The SSID of your Wifi
 ```PW "your-wifi-password"```|Your WiFi password
 ```MQTTUSERNAME "MQTT-User"```|User name for MQTT broker 
 ```MQTTPWD "MQTT-password"```|Password for MQTT broker 
 ```MQTTSERVER "192.168.1.100```|IPAddress (or URL) of your MQTT brokder
 ```MQTTPORT 1883```|Port of MQTT broker
 ```AP_SSID "tm1638mqtt_ap"```|Optional hotspot to broadcast 
 ```AP_PWD "1234567890"```|Password for optional hotspot

### Settings.h
These are settings and options you may wish to update for your install.  They are listed in a summary table here, but described in more detail below where needed. At a minimum, assure the pin definitions match the pins you used on your controller.
SETTING/Example | Valid Values/Purpose
-----------|-------------
```PIN DEFINTIONS```| You should only need to change these if your build uses different pins
```WIFIMODE 2``` |0=AP mode only, 1=Wifi only, 2=both
```MQTTMODE 1```| 0 or 1 - enable/disable MQTT
```SERIAL_DEBUG 1```|0 = Disable (must be disabled if using RX/TX pins), 1 = enable
```WIFIHOSTNAME "tm1638_mqtt"```|Host name for your Wifi/Router
```MQTTCLIENT "tm1638mqtt"```|MQTT Client name - must be unique on your network
```MQTT_TOPIC_SUB "cmnd/tm1638"```|Default topic controller listens on
```MQTT_TOPIC_PUB "stat/tm1638"```|Default topic controller publishes to
```OTA_HOSTNAME "TM1638_mqtt_OTA"```|Hostname broadcast for OTA updates
```ota_flag = true;```|Enable or disable over-the-air updates
```ota_boot_time_window = 2500;```|Time (ms) to initialize OTA on boot
```ota_time_window = 20000;```|Window (ms) to start an OTA update
```high_freq = true;```|Set to 'true' if using high freq CPU > ~100Mhz (most ESP8266/ESP32 boards)
```default_brightness = 5;```|Default brightness at boot. Valid values are 0 -7
```displayMode = 1;```|default mode at boot. 0 = none/updates via MQTT, 1 = clock, 2 = date
```showAlerts = false;```|Used if you implement flashing LED alerts (future planned feature)
```blinkInterval = 1000;```|**v0.52+** Specifies the time the LEDs are on and off when blinking, in milliseconds

**Detailed settings descriptions**

*```WIFI MODE```*
The controller can broadcast a local hotspot in addition to, or instead of, connecting to your WiFi Network.  The hotspot broadcast will be the ```AP_SSID``` you defined in the Credentials.h file.  You must set this option to 1 or 2 for MQTT operations to work.  

*```MQTTMODE```*
This enables or disables MQTT functionality.  Since the purpose of this application is to provide MQTT for the TM1638, it doesn't really make sense to disable MQTT!

*```SERIAL_DEBUG```
If you are using the RX/TX pins on your controller for some purpose, you must disable serial debugging.  Otherwise, it is recommended you leave this setting enabled.

*```WIFIHOSTNAME```
This is the name that will be broadcast to your router and will normally identify the device when you look at connected devices/IP addresses in your router.  You can use any name you like that is compatible with your router, but a meaningful name can help you locate the IP address of your controller if needed.

*```MQTTCLIENT```*
Each MQTT client on your network must have a unique name.  This can be any string value you wish, as long as no other MQTT clients use that name.

*```MQTT_TOPIC_SUB```*
This is the topic that the controller will subscribe to (/#) and generally the topic you will use when issuing commands to the controller (e.g. displaytext, mode).  It can be any valid MQTT topic and can be a simple or compound topic.  For example, you could use a simple topic such as "```tm1638```" or compound such as "```cmnd/tm1638```" depending on how you wish to use or group your MQTT topics.  Do not include a leading or trailing slash (/) in the topic.  Commands issued to this topic generally should **not** have the retained flag set (```retain=false```), or ghost commands may occur upon reboot of the broker or controller.

*```MQTT_TOPIC_PUB```*
This is the topic that the controller will report states and statuses, including button presses on the TM1638.  The topic follows the same naming rules as the ```MQTT_TOPIC_SUB```.  However, these topics will be sent with the retained flag set to true (```retain=true```), as the states need to be maintained between restarts and not expire, resulting in an unkown state.

*```OTA_HOSTNAME```
This is the name that will be broadcast via mDNS for use as a port in the Arduino IDE for performing over-the-air updates.  It should be unique among all your Arduino devices that support OTA updates.  See the wiki topic on OTA Updates for more details on performing over-the-air updates.

*```ota_flag```*
This enables or disables the ability to upload new code via over-the-air updates.  If set to ```false``` updates must be performed via USB.

*```ota_boot_time_window```* (milliseconds)
For the board to begin broadcasting via mDNS for OTA updates, the OTA process much be initialized for a short time on boot up.  If too short, the board may not show up as a port in the IDE.  Too long and it just delays the boot time.  I've found about 2.5 seconds (2500 ms) is the sweet spot.  If your board does not show up as a port in the IDE, you may need to tweak this time.

*```ota_time_window```* (milliseconds)
When the board is placed into OTA mode for uploading (see OTA Updating for how to do this), it enters a blocking mode.  If an upload does not begin in this window, the OTA process is exited and the controller returns to normal operation.  However, since it is a blocking process, allowing too long of a window may result in the ESP8266 watchdog times causing a reboot of the board.  I've found that 20 seconds (20000 ms) is a safe window to avoid reboots.  But this does mean that you must have the code verified and ready to go as soon as the board is put into OTA update mode.  You can experiment with this value, but if you notice the board rebooting before an OTA starts, trying shortening this window.

*```high_freq```*
Faster processors (anything with a frequency of around 100Mhz or higher) can actually send data faster than the TM1638 can handle.  By setting this flag to true, a different internal process is used by the TM1638plus library for communicating with the TM1638.  In most cases, if using an ESP8266 or ESP32, this flag should be TRUE.

*```default_brightness```
The TM1638 has 8 levels of brightness for the 7-segment display and LEDs, from 0 (dimmest) to 7 (brightness).  Set this to the initial brightness level when the controller first boots.  The brightness can then be changed after boot via MQTT command.

*```showAlerts```
This is included for future development where you can use MQTT to flash or blink the LEDs.  It is currently unused. 

*```blinkInterval```
**Available in release 0.52 and later**. Controls how long the lights are on and off when set to blink.  Value is in milliseconds.  If value is set to 1000, LEDs will be on for one second, off for one second and then repeat.  It is recommended that you do not set this value lower than 500.