### Boot Process and Basic Operation

When the controller first boots, it will briefly flash an 'update' message.

![upload_small](https://user-images.githubusercontent.com/55962781/195708739-9698c45f-5634-48aa-90f3-03d2e3427fc9.png)

This is normal and doesn't mean that an update is occuring or is needed.  To enable the mDNS for OTA updates, the module must briefly enter the update mode.  This should only last a couple of seconds, then the display will switch to the default mode as defined in Settings.https

### Default modes and features

A few default modes and button presses have been included in the sketch, primarily to serve as examples and to give the TM1638 some functionality "out-of-the-box".  These are described here, but may be changed, removed or enhanced in future releases.  Always check the release notes for the lastest changes and features.

#### Display Modes and Default Buttons

By default, three different display modes are included.  The display mode may be switched via MQTT or by pressing Button 1 (leftmost button) on the TM1638.  Currently defined modes are:

* 0: No display/manual - this is normally used when the display will be controlled via MQTT commands
* 1: Clock - Displays the time in 12-hour format with A or P (time must be published from another source to MQTT broker... see below)
* 2: Date - Displays the current date as a three-char month and one or two digit day (date must be published to MQTT... see below)

The default mode enabled at boot is specified in the Settings.h file.  If control of the display will be primarily via MQTT, you may wish to set the default to 0.

Button 2 on the TM1638 is currently configured to control brightness.  Pressing will dim the brightness by one step until it reaches zero (dimmest setting), at which point, another button press sets the display back to full brightness (7).  Brightness may also be controlled via MQTT.

#### Time and Date

The date and time displays get the current date or time via MQTT (there is no real-time clock module included in the design).  To display the time, another system (like Home Assistant) needs to publish the time each minute... or the date at midnight each day.. to the appropriate topic. By default, the time is published to MQTT_TOPIC_SUB/hatime (MQTT_TOPIC_SUB is defined in Settings.h) and must have the format of hh:mm in 24-hour format (e.g. 2:16 pm would be published as 14:16).

Similarly, the date should be published to a topic of MQTT/hadate with a format of yyyy-mm-dd.  See the homeassistant folder in this repo for examples of both of these.

If the time and/or date are not available, the time display will show a series of dashes for all eight digits and the date will display Jan 00.

