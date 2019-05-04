The Shelly 1 and 2 are fully supported in Tasmota from version 6.2.1.7<br>
The Shelly 2.5 is supported in Tasmota 6.5.0.8 using below template.

<img src="https://shelly.cloud/wp-content/uploads/2018/11/shelly1_thumb.png" width="250" align="right" />

* [Allterco Shelly 1 Product Page](https://shelly.cloud/shelly1-open-source/)
* [Allterco Shelly 1 Shop: https](https://shelly.cloud/product/shelly-1-open-source/)
* Shelly 2 sales discontinued 
* [Shelly 1 and 2 Initial issue](https://github.com/arendst/Sonoff-Tasmota/issues/2789)
* [Allterco Shelly 2.5 Product Page](https://shelly.cloud/shelly-25-wifi-smart-relay-roller-shutter-home-automation/)
* [Allterco Shelly 2.5 Shop](https://shelly.cloud/product/wifi-smart-home-automation-shelly-25-switch-relay-roller-shutter/)
* [Shelly 2.5 Initial issue](https://github.com/arendst/Sonoff-Tasmota/issues/5592)

## ⚠️️Special Shelly Attention⚠️️

**Do not connect AC power and the serial connection at the same time** 
The GND connection of the Shelly has a 50% chance of being connected to the live AC wire. Connecting serial with your PC will fry your PC.

**Do not connect any additional sensors to serial pins.**
It can at least destroy your Shelly!

**Check the correct jumper position before connecting AC power to Shelly 1.**
If the jumper is set to 12V you will destroy your Shelly!

# [Shelly 1](https://shelly.cloud/shelly1-open-source/)
An ESP8266 with 2MB flash single relay device 42mm "round" in size.

## Serial Connection
Shelly1 comes with a partially exposed programming/debug header which can be used to flash Tasmota on the device. A USB-to-UART adapter is needed as well as a reliable 3.3V with at least 350 mA drive capability. The following diagram shows the device pinout and power source voltage selection jumper.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/shelly/shelly1_pinout-800x433.jpg" height="250" />

## Flash mode
To be able to flash the Tasmota firmware you need to get into flash mode. Therefore connect a wire from GPIO0 to ground. For further information have a look at [bringing-the-module-in-flash-mode](https://github.com/arendst/Sonoff-Tasmota/wiki/Hardware-Preparation#bringing-the-module-in-flash-mode).

## **⚠️️WARNING⚠️️**
Please note what version of the Shelly 1 you have (V1, V2 or V3). The V2 user guide is [incorrect](https://gallery.mailchimp.com/0d9bf8d9ddf1b29f33cb71ba5/images/cb16c7b5-5887-4ef2-b6c1-6e90ccaf648a.png?mc_cid=0a274764f3&mc_eid=05c10a130f). The mains connections are as shown in the image above for all versions of the switch. The labels on the V2 switches are [wrong](https://gallery.mailchimp.com/0d9bf8d9ddf1b29f33cb71ba5/images/cb16c7b5-5887-4ef2-b6c1-6e90ccaf648a.png?mc_cid=0a274764f3&mc_eid=05c10a130f)!

### Video tutorial by BurnsHA
[![](http://img.youtube.com/vi/O5MT5t1DT6A/0.jpg)](http://www.youtube.com/watch?v=O5MT5t1DT6A "")


# Shelly 2
An ESP8266 with 2MB flash dual relay device with Energy Monitoring the size of round 45mm.<br>
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/shelly/shelly2_serial_connection2.jpg" height="250" />

## Templates as of v6.4.1.17
The inbuilt template equals the following:<br>
``{"NAME":"Shelly 2","GPIO":[0,135,0,136,21,22,0,0,9,0,10,137,0],"FLAG":0,"BASE":47}``<br>
An alternative template without switch pull-up is:<br>
``{"NAME":"Shelly 2n","GPIO":[0,135,0,136,21,22,0,0,82,0,83,137,0],"FLAG":0,"BASE":47}``

# [Shelly 2.5](https://shelly.cloud/shelly-25-wifi-smart-relay-roller-shutter-home-automation/)
**Warning (April 10, 2019):** https://www.facebook.com/groups/ShellyIoTCommunitySupport/permalink/2029876037111750/

_This appears to affect a percentage of their entire first run production. **Check your device before powering it on.**_


An ESP8266 with 2MB flash dual relay device with Energy Monitoring. Slightly smaller than the original Shelly 2.

<img src="https://shelly.cloud/wp-content/uploads/2019/01/s25_size2.jpg" height="250" />
<img src="https://shelly.cloud/wp-content/uploads/2019/01/s25_size.jpg" height="250" />

[Internals](https://scontent-atl3-1.xx.fbcdn.net/v/t1.0-9/51092632_10217564446085547_6543895133773889536_o.jpg?_nc_cat=102&_nc_oc=AQnK1H8PXH4F33xiICspBkHRoBBJIxoj_YJHxin3yHWFQTS6LB_PwD4AejRY_FYj4NA&_nc_ht=scontent-atl3-1.xx&oh=5cb978d3ded4e93b0a549723153c2b3f&oe=5CF298EF)

## Serial Connection

**New** Shelly 2.5 model comes with a partially exposed programming/debug header which can be used to flash Tasmota on the device. A USB-to-UART adapter is needed as well as a reliable 3.3V with at least 350 mA drive capability. The following diagram shows the device pinout and power source voltage selection jumper.

<img src="https://shelly.cloud/wp-content/uploads/2019/01/pin_out-650x397.png" height="250" />

## Template
Tasmota 6.5.0.8 and up supports Shelly 2.5 using the following template:<br>
``{"NAME":"Shelly 2.5","GPIO":[56,255,17,255,21,83,0,0,6,82,5,22,156],"FLAG":2,"BASE":18}``

As the Temperature sensor uses the Analog input the firmware needs to be compiled with ``//#define USE_ADC_VCC``.

If you connect momentary switches and want press/double press/hold functionality, use the following template:
``{"NAME":"Shelly 2.5 (buttons)","GPIO":[56,255,17,255,21,127,0,0,6,128,5,22,156],"FLAG":2,"BASE":18}``. Run ``backlog SetOption1 1; SetOption11 1; SetOption32 1`` to enable all three states. Button1 is the button on the back of the device, Button2 and Button3 are the externally connected buttons.

## Flash mode
To be able to flash the Tasmota firmware you need to get into flash mode. Therefore connect a wire from GPIO0 to ground. For further information have a look at [bringing-the-module-in-flash-mode](https://github.com/arendst/Sonoff-Tasmota/wiki/Hardware-Preparation#bringing-the-module-in-flash-mode).

## Calibration
Tasmota will disable serial logging after a restart as the communication between Tasmota and the Energy Monitoring chip is using the same serial interface. Make sure not to enable `SerialLog` as it will interfere with the Energy Monitoring functionality.

To calibrate the Energy monitoring feature connect a known load and execute the commands shown below. Assumed an AC voltage of 240V, a resistive load of 60W and a line frequency of 50Hz. With a load of 60W the current should be 60W / 240V = 0.25A.
```
FrequencySet 50.000
PowerSet 60.00
VoltageSet 240.0
CurrentSet 250.0
```
Pause a few seconds between executing the commands as the communication between Tasmota and the Energy Monitoring chip is a serial interface which can take over a second to complete.

## Use rules to control shutter endpoints

As the Shelly 2 contains energy monitoring you can use rules to power off the shutter when too much current is drawn at the end point. The below rule will power off both directions when the current becomes more than 500mA.

```
rule on energy#current>0.500 do backlog power1 0; power2 0 endon
rule 1
rule 5
```

## Ghost switching
The shelly 2 inputs appear to notoriously susceptible to interference. Therefore ghost switching can happen.

You might want to experiment with the switch debounce delay. It is set to 50 milliseconds by default.

Use command `switchdebounce 100` to change it to a less sensitive value, which might work better. The value can change up to 1000 milliseconds.

Some issues were reported for this topic. You can have a look at the following search query: https://github.com/arendst/Sonoff-Tasmota/issues?utf8=%E2%9C%93&q=ghost+shelly

## Pullup or no pullup
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/shelly/shelly2pullup.png" width="250" align="right" />
The shelly 2 inputs may or may not need pullups for SW1 and SW2 to work correctly. Default state is pullups enabled.

To disable pullups either use command SetOption62 1 or select the option from the GUI.

Refer to the following issue: https://github.com/arendst/Sonoff-Tasmota/issues/4841

## Video tutorial by digiblurDIY
[![](http://img.youtube.com/vi/mSENAY9_AlI/0.jpg)](http://www.youtube.com/watch?v=mSENAY9_AlI "")
