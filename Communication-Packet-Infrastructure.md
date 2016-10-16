# Communication Packet Infrastructure

This page describes how the data packets are formatted that are sent from the Multicorder to the App via Bluetooth or wired Serial connection.  Please refer to this infrastructure when making alterations to the code to ensure that the app can properly read outputs of the case.
***

## Overview

The basic data packet will look like this (refer to the key below for an explanation

DEVICEID/STATUS/
* DEVICEID: 6 byte unique identifier of the device, serves for validation of signal and for identification of the device by the application.  Follows the following real character format: ABC123 where "ABC" are ASCII characters and 1,2, and 3 are three separate integers between 0 and 255 each.

* STATUS: a 2 byte status indicator, indicating the status of the device.  The key is as follows:
   1. The first byte represents the activity status of the device, where the value is between 0 and 255, where 0 means no activity is currently being done by the device, and greather than zero corresponds to 