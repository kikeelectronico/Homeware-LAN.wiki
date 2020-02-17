Homeware LAN uses MQTT for communicate with your hardware devices. You can use any example and library that you want in order to make it work.

# Connection data
**Host**: It is the IP of your Raspberry Pi.

**Port**: 1883

# Topics
## Homeware to hardware
Each device has its own topic that will be used by Homeware to send information to the device.

The **topic for each device** is ```device/<device-id>``` where ```<device-id>``` is the id of each device.

The data that Homeware will sent depends on the device type and is a JSON formatted string. Find the reference on the [Data section](#Data) on this page.

## Hardware to Homeware
The hardware can send data back to Homeware sending the data to the topic ```control``` and using the next format:

```
{"id":"<device-id>","param":"<param-to-change>","value":"<new-value-for-param>","intent":"<new-intent>"}
```
### Example
Imagine that we have a smart bulb witch device id at Homeware is light001 and we want to change its brightness to 80%.

```
{"id":"light001","param":"brightness","value":"80","intent":"<new-intent>"}
```

The last parameter that must be configured is the intent, it can be set to:

```execute``` -> Means that we only want to store the new value.
```rules``` -> Means that we want to stores the new value and verify all rules. It could be interesting if we know that one or more rules uses the parameter that we are changing as a trigger for do another job.
```request``` -> It will be address in other moment.

So, the complete request can be something like: 

```
{"id":"light001","param":"brightness","value":"80","intent":"execute"}
```

Yo can see all the params and its possibles values on the [Data](#Data) section on this page.

# Data
Homeware sends data over MQTT using a JSON format. The content of the JSON depends on the device type.

## LIGHT

WIP

