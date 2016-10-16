# Communication Packet Infrastructure

This page describes how the data packets are formatted that are sent from the Multicorder to the App via Bluetooth or wired Serial connection.  Please refer to this infrastructure when making alterations to the code to ensure that the app can properly read outputs of the case.
***

## Overview

The basic data packet will look like this (refer to the key below for an explanation

> **DEVICEID/STATUS/MEASUREMENT.../CLOSURE**

* DEVICEID: 6 byte unique identifier of the device, serves for validation of signal and for identification of the device by the application.  Follows the following real character format: ABC123 where "ABC" are ASCII characters and 1,2, and 3 are three separate integers between 0 and 255 each.

* STATUS: a 2 byte (optional 3) status indicator, indicating the status of the device.  The key is as follows:
   * The first byte represents the activity status of the device, where the value is between 0 and 4 where 0 means no activity (standby mode), 1 means it is currently reading from sensors, 2 means it is receiving information from the app, 3 indicates an error in instruction interpretation and 4 means there is a system error.
   * The second byte represents the number of sensor values included in the packet (variable depending on the sensor settings
   * The third option byte represents the battery status of the device (integer between 0 and 255).  **NOTE** this third byte is optional and is only transmitted every 50 packets

* MEASUREMENT: a 3 byte (optional 4) value for each sensor measurement.
   * The first byte is a sensor index (0-255, this value is translated to a sensor name on the phone
   * The second bytes is used to send the measurement value in the form of an unconverted or converted value.  
   * The third byte indicated whether the value is converted or unconverted. 
   * A fourth byte can be used if the data value is too larger for a single byte.  The third byte will indicate whether or not the value is extended to a fourth byte.

* CLOSURE: The connection's "footer" meaning that it contains any non-critical error codes as 1 - 2 byte, and closes with the device's ID.  It can be up to 6 bytes long (depending on the error)
