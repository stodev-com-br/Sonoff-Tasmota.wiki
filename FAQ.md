### Installation
 1. [Cannot enter flash mode](#A1)
 2. [Flashing issues](#A2)
 3. [Firmware update with file upload not working](Upgrading#upgrade-by-file-upload)
 4. [Device is hot! or There was white smoke!](#A4)
 5. [Sonoff 4CH V2 / Sonoff Dual V2 won't flash](#A5)
 6. [Flashing fails on MacOS High Sierra](#A6)
### Wi-Fi
 1. [Cannot connect to Wi-Fi](#B1)
 2. [Entered wrong Wi-Fi information](#B2)
 3. [Device often reconnects to Wi-Fi](#B3)
 4. [Wi-Fi stops working](#B4)
 4. [Control device from outside my network](https://github.com/arendst/Sonoff-Tasmota/issues/5352)
### MQTT
 1. [Cannot connect to my MQTT broker](#C1)
 2. [Frequent MQTT reconnects](#C2)
 3. [What's Topic, GroupTopic and FallBack Topic](https://github.com/arendst/Sonoff-Tasmota/wiki/Tips#topic-grouptopic-and-fallback-topic)

### Device
 1. [How do I configure this unknown device](Configuration-Procedure-for-New-Devices)
 2. [Relay clicks/LED flashes at 1 sec interval](#D2)
 3. [Status LED blinking](#D3)
 4. [Random (ghost) switching](#D4)
 5. [Device resets to defaults every minute or so](Button-usage#pressing-the-button-for-over-40-seconds)
 6. [Cannot find my device in Modules](#D6) 
 7. [Device keeps restarting after changing config over MQTT](#D7)
 8. [Can you add this unsupported sensor to Tasmota](D8)
 9. [Frequent status updates in console and MQTT](#D9)
 10. [Web interface asks for password](#D10)
 11. [Power monitoring shows wrong values](#D11)
 12. [Power monitoring resets Energy Today mid-day](https://github.com/arendst/Sonoff-Tasmota/issues/5571)
 13. [Sensors don't show values](#D13)
 14. [Timers trigger at wrong time](#D14)
 15. [Autodiscovery in Home Assistant doesn't work](#D15)
 16. [Why is my changed config not loaded?](#D16)
 17. [How do I invert the output of the green LED on the Sonoff basic so the LED is on when the relay is off?](#D17)
 18. [What is an Arduino core?](#D18)
 19. [Config problems](#D19)

### [I cannot find an answer to my problem here](#I-cannot-find-an-answer-here)
## Installation
<a id="A1"></a>
### Cannot enter flash mode
Be sure to press the button correctly, you must "feel" a click. If your on-device button doesn't allow you to enter flash mode or there is no GPIO0 broken out to the PCB, you can always connect GND to the GPIO0 pin directly on the chip. Search on the Internet for your chip's pinouts and use [the tutorial](https://github.com/arendst/Sonoff-Tasmota/wiki/Hardware-Preparation#bringing-the-module-in-flash-mode). Be sure to keep GPIO0 grounded long enough (3-5 seconds) before disconnecting to ensure the chip has booted completely into programming mode.

<a id="A2"></a>
### Flashing issues
Double check if you wired the device the serial-to-USB adapter correctly. Almost every device needs RX and TX pins switched to TX and RX. See [Hardware Preparation](Hardware-preparation) for more.

Another common problem are the jumper cables used. Try another cable if you keep getting connection errors or check the cables for connectivity. Most of them are made cheaply and it happens quite often that those cables do not offer a good connection because of bad crimping or broken copper lines in them.

Be sure to use a **USB Data Cable** and not a cheap loading cable for mobile phones for connecting the serial-to-USB adapter to your computer. If you are unsure, just try another USB cable. Data USB cables are often thicker than the normal loading cables (and more expensive).

Another problem can be the difficulties in getting the ESP chip into [programming mode](#cannot-enter-flash-mode) when it boots. 

If the flash still fails or the progress interrupts, it could be that your computer or serial-to-USB adapter doesn't provide enough power to the device. Try another computer or use an external power supply (3.3V one).
   
Use the correct serial-to-USB adapter driver. Check the model of your adapter chip and get the correct driver.

If the flash completes successfully, but you get a hash mismatch (esptool.py error message `A fatal error occurred: MD5 of file does not match data in flash!` ensure that your 3.3v current is sufficient. Workarounds include using a dedicated _bread board power supply_ or using the 3.3v output of an additional microcontroller. If using an additional power supply to power the device, be sure to use a common ground for the power supply, the device to be flashed and the serial-to-USB adapter.

If esptool.py stops at "Uploading stub...", use --no-stub 

<a id="A4"></a>
### Device is hot to the touch
Remember - **NEVER EVER FLASH WITH 5V!**?

Better unpower your device and check if the wiring is correct and the voltage is on your FTDI is set to 3.3V. 
If you've connected VCC to the wrong pin it might cause your device to overheat and destroy it.

### There was white smoke and the device doesn't work anymore!
Yes, you've released the fabled "white smoke", the mysterious substance all electronic devices work on. 

In the immortal words of Doctor Bones: **It's dead Jim!**

<a id="A5"></a>
### Sonoff 4CH V2 / Sonoff Dual V2 won't flash
Testing with two different (fairly new) FTDI boards and two Sonoff 4CH v2.0 and the Sonoff Dual v2.0 boards I found that I was getting errors uploading sketches i.e. "warning: espcomm_sync failed" basically a lack of communication between the two devices.

I found that the problem in both Sonoff's was that instead of the FTDI Sonoff cross-over TX->RX and RX->TX I had to do TX->TX RX->RX this then allowed me to upload the sketch.

<a id="A6"></a>
### Flashing fails on MacOS High Sierra
Related to issue [#957](https://github.com/arendst/Sonoff-Tasmota/issues/957#issuecomment-338779258).

Solution:
1. Install the VCP drivers for Mac from the FTDI website : http://www.ftdichip.com/Drivers/VCP.htm
2. After install, reboot (it does not work if you do not reboot).
3. After reboot, plug the FTDI USB/serial converter. Accept the security alert from MacOS.
4. Restart the flash process. It works!

## Wi-Fi
<a id="B1"></a>
### Cannot connect to Wi-Fi 
If your device does not connect to your Wi-Fi and you've made sure the Wi-Fi credentials are correct, it is caused by using special chars or white spaces in your SSID or Password of your Wi-Fi. Remove them and try again. Other reason can be using an SSID longer than the allowed 32 characters.

With some Wi-Fi routers (i.e. Linksys with DD-WRT), you may have conflicts with the 5GHz radio. Don't choose _"Mixed"_ option. Select _"AC/N-Mixed"_ instead. Moreover, you probably should disconnect 5GHz radio during the configuration process.

DD-WRT also has Wi-Fi Multi-Media (WMM) enabled by default.  Disabling WMM can resolve connectivity issues.

<a id="B2"></a>
### I entered the wrong Wi-Fi information
Every device with a button can initiate Wi-Fi AP configuration mode with 4 short presses of the button. 

If you flashed a light bulb or any device without a built-in button and entered wrong Wi-Fi password you now have a device that won't connect to your Wi-Fi and you have no button to force [Wi-Fi Configuration](Button-usage).

To solve this you can try creating a new Wi-Fi AP with the same SSID and no (none) authentication. Use an old router, a mobile phone or, if you're desperate, change the settings on your main router (but remember to turn authentication back on when you're done. Depending on the router/phone it will ignore the wrong Wi-Fi password since authentication is set to none and let your Tasmota flashed device connect to it. 

Now simply connect to the same AP and open the web UI, triple check your ssid and password, enter some simple info for `SSID2` which you can create as a hotspot on your phone and save.

If you are unsure what SSID you have entered, you can try to find that with special Wi-Fi sniffing tools. For example [Nirsoft WifiChannelMonitor](https://www.nirsoft.net/utils/wifi_channel_monitor.html) can show your mistakenly configured SSID name.

<a id="B3"></a>
### Wi-Fi reconnects

First thing to try when having Wi-Fi issues:

   Erase all flash using esptool.py or esptool.exe and flash via serial (as explained [here](Flashing#erase-firmware)) using the latest precompiled bins from http://thehackbox.org/tasmota/.

   This approach has solved most of the reported issues. Sometimes this is due to a bad flash, a bad OTA or invalid data that remains in the flash where the SDK memory is.

If you still have issues, you should look into your Wi-Fi network:

   - Check the Wi-Fi channel availability and noise with an Android app like Wi-Fi Analyzer. Disable Auto Channel in your Wi-Fi router and select any Wi-Fi channel that is not very congested in your area.
   - Disable Wi-Fi Repeaters and Mesh Networks.
   - Check Wi-Fi signal in your device.

   The same Mesh may be stable in one area and lead to unwanted Tasmota reconnects in other areas, presumably when the signals of access points overlap with similar strength. If disabling Mesh Networks is not an option, then keeping the network busy, e.g. by issuing a Ping from another host every 20 seconds has helped to avoid the reconnects.

<a id="B4"></a>
### Wi-Fi Stops Working
There have been many reports of Wi-Fi no longer working after it was working for a while.

Every time this has been reported, it's ended up being a hardware or signal interference problem.

On the hardware side, we've seen reports of bad solder joints on the board that when touched up seem to solve the problem (capacitors being loose can cause this) or low quality/weak power supplies or voltage regulators that cannot cope with the power requirements of Tasmota or have degraded over time.

We've also seen reports then when a specific LED light bulb was hooked up near one, the signal quality dropped to unusable.

All you can really do is check the solder joints, move the device closer to your Access Point. If all else fails, replace the device.

## MQTT
<a id="C1"></a>
### Cannot connect to my MQTT broker
Make sure you've [configured MQTT](MQTT) correctly. If that didn't solve the issue check your MQTT broker logs. 
Most likely problem is your broker doesn't allow logins for your Tasmota configure user and password or your ACL settings do not include your device.

In some very specific cases the MQTT broker code clashes with the Arduino Core and doesn't allow a connection. In that case create a different user for your device, try another core binary or a different MQTT broker.

<a id="C2"></a>
### Frequent MQTT reconnects
Most MQTT reconnect messages are linked with Wi-Fi instability first. Resolve any Wi-Fi issue first!

If the console shows repeated messages like:
```
02:32:54 MQTT: tele/MYSONOFF/LWT = Online (retained)
02:32:54 MQTT: cmnd/MYSONOFF/POWER = 
02:32:55 MQTT: Attempting connection...
02:32:56 mDNS: Query done with 0 mqtt services found
02:32:56 MQTT: Connected
```
or your mosquitto broker log shows messages like this -
```
1496455347: New client connected from IP_addr_1 as SONOFF (c1, k15, u'SONOFF_USER').
1496455349: New connection from IP_addr_1 on port 1883.
1496455349: Client SONOFF already connected, closing old connection.
1496455349: Client SONOFF disconnected.
1496455349: New client connected from IP_addr_2 as SONOFF (c1, k15, u'SONOFF_USER').
1496455350: New connection from IP_addr_2 on port 1883.
1496455350: Client SONOFF already connected, closing old connection.
1496455350: Client SONOFF disconnected.
```
You have more than one device connected with the same %topic% defined. Its important that each device has a unique %topic% instead of the default `sonoff`.

If that is not the issue, erase all flash using esptool.py or esptool.exe and flash again by wire (as explained [here](#esptool-usage)) using the latest precompiled bins with core v2.3 from http://thehackbox.org/tasmota/020300/.

For MQTT disconnections with Arduino core v2.5.2, please try command:

   `Sleep 0`

## Device
<a id="D2"></a>
### Relay clicks and LED flashes at 1 sec intervals
This indicates that your device did not get flashed properly. In this case it will toggle all it's pins at 1 sec intervals. A flash erase and a new flash is required.
<a id="D3"></a>
### Status LED blinking
Your device status LED blinks repeatedly when Wi-Fi and/or MQTT is not connected. If you're not using MQTT and did not configure it the status LED will still keep blinking.

You can disable status LED blinking using:
```
Backlog LedPower 0; SetOption31 1
```


<a id="D4"></a>
### My device randomly switches on and off. Do I have ghosts in my house?
Most of the issues with random, or "ghost", switching are related to MQTT retain settings. In short, your MQTT broker is retaining a message with the POWER status of the device which gets applied on reboots. [Solution here](PowerOnState-Configuration#side-effects-with-using-mqtt-messages) 

In some cases, adding a switch to a device causes ghost switching. In this case, you may need to add a [low pass filter](https://www.youtube.com/watch?v=aq8_os6g13s&ab_channel=DrZzs) to dampen any spikes on the input. In the case of the Sonoff T1, a modification to [change the filter capacitor](https://github.com/arendst/Sonoff-Tasmota/issues/5449#issuecomment-478471697) on the PCB may be required.

This short [10 minute video by TheHookUp](https://www.youtube.com/watch?v=31IyfM1gygo&t=15s) nicely explains what it is and how to prevent it. 

Other cause can be of electrical nature. Ff you have connected an external switch using long wires they can pick up stray signals and cause the voltage on the GPIO to vary. [Solution here](https://github.com/arendst/Sonoff-Tasmota/wiki/Expanding-Sonoffs#electrical-considerations) 

<a id="D6"></a>
### Cannot find my device in Modules

If you flashed a device which is not listed in the Modules list, use [Templates](Templates) to configure your device. Try looking for it first in the [Templates Repository](http://blakadder.github.io/templates).

<a id="D7"></a>
### Device keeps restarting after changing config over MQTT
If you changed configurations over MQTT, the command can fail due to a bug and the command is repeatedly sent, causing the device to restart.

The restart is normal if you change something at the device configuration.

You need to clear the retain messages of your HA/Broker/MQTT Server.

Read also:
- [#2140](https://github.com/arendst/Sonoff-Tasmota/issues/2140)
- [#2658 (comment)](https://github.com/arendst/Sonoff-Tasmota/issues/2658#issuecomment-387112217)
- [#2716](https://github.com/arendst/Sonoff-Tasmota/issues/2716)

<a id="D8"></a>
### Can you add this unsupported sensor to Tasmota

Short answer: **NO!**

Long answer: There is not enough time in our coders lives to take requests, if you can code a driver for that sensor and submit a PR it will be considered, otherwise you can only wait for someone else to do it.

<a id="D9"></a>
### Tasmota is sending a lengthy status update (`STATUS` - `STATUS11`) every 5 seconds. What's going on?
Turn off [TasmoAdmin](TasmoAdmin)! It is polling your device with `STATUS 0` command with a HTTP request every 5 seconds which causes the status updates and unneccessary stress load on the device. In some cases it might even interfere with normal device operation.

<a id="D10"></a>
### I modified the Web Admin password (`Configure Other`) and now I cannot access the web interface.
You have set up a password for the web interface. You can login with the username `admin` and the password you entered.

However, if you don't remember that password there are a few options you can try to gain access to the web interface again.

1. Reset the password using the [`WebPassword`](Commands#webpassword) command.

   - If you have serial connection to the device: Execute `WebPassword 0` using a serial terminal interface.

   - If you have configured MQTT: Send `0` to `cmnd/<device-topic>/WebPassword`.  You can send it from any [MQTT client](http://www.hivemq.com/blog/seven-best-mqtt-client-tools). You can also use another Tasmota device using the [`Publish`](Commands#publish) command - Execute `Publish cmnd/<device-topic>/WebPassword 0` from that device's Console.

2. If the options above are not available:
   Since Tasmota uses GET request for forms, the password may be in your browser history. Look there for entries with the name you configured for the device. For example, in the following link:

   ```http://[device-ip]/co?t1={"NAME":"Generic"'"GPIO":[23'22'24'17'134'132'0'0'131'52'21'0'0]'"FLAG":0'"BASE":67}&p1=SecretPassword&b1=on&a1=Sonoff&a2=Sonoff2&a3=Sonoff3&a4=Sonoff4&b2=0&save=```

   the `p1` parameter contains the password for the web interface (`SecretPassword` in this case).

   _Note: special characters may appear as the characters' corresponding ASCII hexadecimal codes (e.g., "\{" = '\%7B', etc.)_

3. If you had set up `WifiConfig 7` as your Wi-Fi fallback method (by previously executing [`WiFiConfig`](Commands#wificonfig) in the Console),  you can reset the device by booting it into Wi-Fi Manager mode. If the SSID configured in the device is not available (e.g., turn off the router), the device will fallback to that restricted Wi-Fi Manager Mode.

4. If your device has a physical push-button, reset the firmware to the default settings as detailed [here](Button-usage#pressing-the-button-for-over-40-seconds).

5. If nothing helps, then you have to [flash the firmware](Flashing) again using the serial interface. Be sure to erase the flash memory before uploading the binary.

<a id="D11"></a>
### Power monitoring shows wrong values
If the values shown in the Web UI don't seem right and you're using a Supported Module you need to [calibrate the power monitoring sensor](Power-Monitoring-Calibration).

In case you're using a template you created yourself or found in our Templates Repository try the calibration method first. If the values are still wrong or unrealistic the power monitoring sensors' GPIOs are not configured correctly and you will need to find the correct GPIO assignments before proceeding.

<a id="D13"></a>
### Sensors don't show values
Make sure your sensor is properly wired and the GPIOs assigned. 
Your vanilla `sonoff.bin` doesn't have complete sensor support. Make sure you've installed sonoff-sensors.bin that support the largest number of sensors. Some sensors require enabling in the code and compiling your own binary. See [Builds](Builds) for a comprehensive list of supported components.

<a id="D14"></a>
### Timers trigger at wrong time
Check if Tasmota is updating its device time over the preconfigured NTP servers and that the time matches your local time. If not, adjust your [`TimeZone`](Commands#timezone) or Daylight Saving Time 

<a id="D15"></a>
### Autodiscovery in Home Assistant doesn't work
Binary sonoff-basic.bin (which comes packaged with Tuya Convert) does not support autodiscovery. Please upgrade to sonoff.bin or similar release that supports this feature.

Make sure its enabled in Tasmota it with `SetOption19 1` and you configured the  Home Assistant MQTT integration with Discovery enabled.

<a id="D16"></a>
### Why is my changed config not loaded?
If you have flashed a precompiled binary, be aware that all the configuration made after the flash (Wi-Fi, MQTT, topics, names, rules, etc) will be lost in a factory firmware reset.

**In short**: The CFG_HOLDER is the place where the config is stored on your device. The device checks if a config is saved in this CFG_HOLDER (value from the my_user_config.h) and always loads this if exists.
=> won't load new applied configs in your my_user_config.h

To get the new config on your device, you need to change the CFG_HOLDER.
BUT: You should always try to stay on the default CFG_HOLDER, to reach this, you need to flash two times

- change your config in the my_user_config.h or better user_config_override.h
- change the CFG_HOLDER number. +1 or -1 is enough (e.g. 0x20161208)
- flash
- change the CFG_HOLDER back to default ( 0x20161209 )
- flash again

After this, your new config is saved in the default CFG_HOLDER on your device. 

This is necessary to avoid losing your config if you update to a new firmware by using the pre-build images or if you forget to change the CFG_HOLDER to your custom one if you build the firmware yourself.

**How CFG_HOLDER works**: The config of your Tasmota is stored in an area of the flash memory (flash config area or _FCA_). Using a new device (where Tasmota firmware runs the first time) the FCA does not contain a Tasmota configuration so on the very first start of Tasmota it uses your settings from _my_user_config.h_ or _user_config_override.h_ and copy this into the FCA.
To prevent that the following Tasmota starts will overwrite your FCA settings again (e.g. because you has changed some things using commands) the FCA will be marked by a header value to indicate not copy the values from _my_user_config.h_/_user_config_override.h_ again. This header becomes the value from CFG_HOLDER.

On every start the device compares the header of FCA with the CFG_HOLDER from your source code and only if this header value is not identical, Tasmotat will copy the data from my_user_config.h/user_config_override.h to flash settings area - this is normally only the case on a fresh device or if you has changed the CFG_HOLDER value.

**Summary**: To force Tasmota to overwrite current (valid or invalid) settings in FCA with your settings from _my_user_config.h_/_user_config_override.h_ you can
- change CFG_HOLDER value once, compile, reflash device (as described above). To avoid overwriting settings by new versions don't forget either
  - repeat the step above using original CFG_HOLDER value
  - or never forget to change CFG_HOLDER value for even all upcoming version to your value
- or use the command `Reset 1` or `Reset 2` after changes in your _my_user_config.h_/_user_config_override.h_ without the need to double reflash your device and/or double change your CFG_HOLDER value:
  - change values in _my_user_config.h_/_user_config_override.h_
  - leave CFG_HOLDER as is
  - start your device and issue command `Reset 1` or `Reset 2`

<a id="D17"></a>
### How do I invert the output of the green LED on the Sonoff basic so the LED is on when the relay is off?
[`LedState`](Commands#ledstate) default value is `1` (on) - Show power state on LED. The LED can be disabled completely with `LedState 0` (off).  However, there is no option to invert the output of the green LED on the Sonoff basic.

<a id="D18"></a>
### What is this Arduino Core

Arduino Core (open source) are the core libraries for ESP8266/ESP8285 chips to make them Arduino Framework Compatible. This Core is programmed on top of the Espressif SDK (closed source). 

You can see the Arduino Core Version and the Espressif SDK Version on the Tasmota WebUI under the Information Menu entry.
Example: Core-/SDK-Version: **2_3_0**/1.5.3(aec24ac9)

* 2.3.0
  - All Tasmota features work
  - Modem Sleep works to save energy (see [Energy Saving](Energy-Saving))
  - Web UI is slower
  - Low RAM Available - Not many features can be enabled at once (sensors, etc)
  - Has the Krack Vulnerability
  - Software Serial can produce a restart exception (not enough RAM) if several features are enabled. (So, in this case only hardware serial will work - TX and RX pins)
  - Most Wi-Fi Repeaters produces conflicts and disconnections
  - Mesh Networks are not supported
  - Some Routers of brands (Ubiquiti and Fritzbox) produce conflicts and disconnections
  - If the Wi-Fi router has auto channel, channel switching is reliably  managed by this core. 

* 2.4.0:
  - This core has several bugs and produces Wi-Fi disconnections. Do not use.

* 2.4.1:
  - This core has several bugs and produces Wi-Fi disconnections. Do not use.

* 2.4.2:
  - All Tasmota features work
  - Modem Sleep doesn't work but Tasmota has a CPU dynamic sleep to save energy, so it is not a big issue for this core
  - Web UI is faster
  - Serial Software exceptions of 2.3.0 are solved
  - Krack Vulnerability is solved.
  - More RAM is available
  - Firmware is a little bigger in flash size
  - Most Wi-Fi Repeaters produce conflicts and disconnections
  - Mesh Networks are not supported
  - Some Routers of brands (Ubiquiti and Fritzbox) produce conflicts and disconnections
  - If the Wi-Fi router has auto channel, channel switching is not reliably  managed by this core. Use Fixed Channels in the router instead.

* 2.5.0: 
  - This core has some unsolved issues. Do not use.  

* 2.5.2 (bug fix release of 2.5.0 and 2.5.1): 
  - All Tasmota features work
  - Extend PWM resolution for low brightness lights [(Details)](https://github.com/arendst/Sonoff-Tasmota/pull/5742)
  - Modem Sleep doesn't work but Tasmota has a CPU dynamic sleep to save energy, so it is not a big issue for this core
  - Alexa works
  - Web UI is fast
  - Serial Software exceptions of 2.3.0 are solved
  - Krack Vulnerability is solved.
  - More RAM is available compared to 2.4.2
  - Firmware is a little bigger in size compared to 2.4.2
  - Most Wi-Fi Repeaters don't produces conflicts or disconnections
  - Mesh Networks are supported
  - Most Routers of brands Ubiquity and Fritzbox don't produces conflicts or disconnections
  - If the Wi-Fi router has auto channel, channel switching is not reliably  managed by this core. Use Fixed Channels in the router instead.

<a id="D19"></a>
### Config problems 

Can cause boot loops, items to not appear, wrong config values, etc

By default, this firmware tries to preserve the existing config (to support automated updates via OTA upgrades), but various things can happen that cause the existing config to be a problem. Its frequent when upgrading from old releases without following the [migration path](Upgrading#migration-path-for-older-releases).

When you change the settings in the code, that doesn't directly change the settings on the running machine when you load it. What happens is that when it boots up, the firmware looks to see if it has a valid config (is it an upgrade to an older Tasmota version), and if the CFG_HOLDER value is in the right place,it assumes that the existing config is valid. If it doesn't find the right value, it assumes that this is not an upgrade and takes the compiled-in config data and writes it out to the config area.

There are multiple ways to force the config to what's set in my_user_config to recover a system.

1. hold button1 down for 40 seconds
2. issue a reset command (``reset 1`` via the web console, ``/cmnd/sonoff/reset 1`` via mqtt)
3. change the value of CFG_HOLDER in my_user_config and re-flash the device (CFG_HOLDER is a 0xYYYYDDMM setup. Just change it to today. Any future updates should not be hindered by that).


## I cannot find an answer here
Check the [Troubleshooting](Troubleshooting) section or join [Discord](https://discord.gg/Ks2Kzd4), [Telegram](https://t.me/tasmota) or [Community Forum](https://groups.google.com/d/forum/sonoffusers) for direct help from our community.
