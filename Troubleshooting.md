# Common issues (in no particular order):

- [Wi-Fi Stops Working](#Wi-Fi-stops-working)
- [Wi-Fi Does Not Connect](#Wi-Fi-does-not-connect) - mainly on a freshly flashed device 
- [Wi-Fi Issues, Arduino Core and SDK](#Wi-Fi-issues-arduino-core-versions-and-espressif-sdk)
- [Random (ghost) switching](https://www.youtube.com/watch?v=31IyfM1gygo&t=15s)
- [Relay clicks/LED flashes at 1 sec interval](#relay-clicksled-flashes-at-1-sec-interval)
- [Running out of memory](#running-out-of-memory)
- [Config problems ](#config-problems-can-cause-boot-loops-items-set-in-my_user_config-to-not-appear-etc) (can cause boot loops, items set in my_user_config to not appear, etc)
- [CFG_HOLDER explained](#cfg_holder-explained)
- [Flashing Issues](#flashing-issues)
- [Flashing is failing under MacOS High Sierra](#flashing-is-failing-under-macos-high-sierra)
- [Update over WebUI not working](#update-over-webui-not-working) - "Upload buffer miscompare" error
- [Esptool/Flashing 'Timed out waiting for packet header'](#esptoolflashing-timed-out-waiting-for-packet-header)
- [esptool usage](#esptool-usage)
- [PlatformIO + esptool](#platformio--esptool)
- [Device keeps restarting](#device-keeps-restarting--after-changing-config-over-mqtt-)  after changing Config over MQTT
- [Disconnects and Reconnects](#disconnects-and-reconnects) - MQTT Log, already connected, no service found
- [Troubleshooting Tools](#troubleshooting-tools)
   - [Logs](#logs)
   - [Crashdumps](#crashdumps)

## Wi-Fi Stops Working
There have been many reports of Wi-Fi no longer working when it was working for a while.

Every time this has been reported, it's ended up being a hardware or interference problem.

On the hardware side, we've seen reports of bad solder joints on the board that when touched up seem to solve the problem (capacitors being loose can cause this)

We've also seen reports then when a specific LED light bulb was hooked up near one, the signal quality dropped to unusable.

All you can really do is check the solder joints, move them around (try hooking up different loads), and if all else fails, replace the units.

## Wi-Fi Does Not Connect
If your device does not connect to your Wi-Fi, its mostly causing by special chars or white spaces in your SSID or Password of your Wi-Fi. Remove them and try again.

(Don't forget to change the CFG_HOLDER => [CFG_HOLDER explained](#cfg_holder-explained) ) 

With some Wi-Fi routers (i.e. Linksys with DD-WRT), you may have conflicts with the 5GHz radio. Don't choose _"Mixed"_ option. Select _"AC/N-Mixed"_ instead. Moreover, you probably should disconnect 5GHz radio during the configuration process.

DD-WRT also has Wi-Fi Multi-Media (WMM) enabled by default.  Disabling WMM can resolve connectivity issues.

**LAMP DEVICES (Log in Failure on WLAN after Flash Procedure)**
* The SSID must be correct in Device Settings and Router Settings.
* Configure a mobile phone or an old router WITHOUT Encryption or Authentication and activate DHCP.
* Works on Fritzbox Fon and WLAN 7112

## Wi-Fi Issues, Arduino Core Versions and Espressif SDK

* For anyone having Wi-Fi problems, please try:

   Erase all flash using esptool.py or esptool.exe and flash again by wire (as explained [here](#esptool-usage)) using the latest precompiled bins from http://thehackbox.org/tasmota/.

   This approach has solved most of the issues. Sometimes this is due to a bad flashing, a bad OTA, or invalid data that remains in the flash where the SDK memory is.

* For anyone having MQTT disconnections, please try:

   Erase all flash using esptool.py or esptool.exe and flash again by wire (as explained [here](#esptool-usage)) using the latest precompiled bins with core v2.5.0 from http://thehackbox.org/tasmota/020500/.

* For anyone having MQTT disconnections with core v2.5.0, please try in the console:

   `Sleep 0`

* If any of the previous solutions don't work in your network please use latest Tasmota version with core v2.3.0:

   - Master: http://thehackbox.org/tasmota/release/020300/
   - Development: http://thehackbox.org/tasmota/020300/

* If you still have issues, you should look into your Wi-Fi network:

   - Check the Wi-Fi channel availability and noise with an Android app like Wi-Fi Analyzer. Disable Auto Channel in your Wi-Fi router and select any Wi-Fi channel that is not very congested in your area.
   - Disable Wi-Fi Repeaters and Mesh Networks.
   - Check Wi-Fi signal in your device.

   The same Mesh may be stable in one area and lead to unwanted Tasmota reconnects in other areas, presumably when the signals of access points overlap with similar strength. If disabling Mesh Networks is not an option, then keeping the network busy, e.g. by issuing a Ping from another host every 20 seconds has helped to avoid the reconnects.

### Arduino Core differences

Arduino Core (open source) are the core libraries for ESP8266/ESP8285 chips to make them Arduino Framework Compatible. This Core is programmed on top of the Espressif SDK (closed source).

You can see the Arduino Core Version and the Espressif SDK Version on the Tasmota WebUI under the Information Menu entry.
Example: Core-/SDK-Version: **2_3_0**/1.5.3(aec24ac9)

* 2.3.0
  - All Tasmota features works
  - Modem Sleep works to save energy (see [Wiki Energy Saving](https://github.com/arendst/Sonoff-Tasmota/wiki/Energy-Saving))
  - WEB UI is slow
  - Low Ram Available - Not much features can be enabled at once (sensors, etc)
  - It has the Krack Vulnerability
  - Software Serial can produce a restart exception (not enough RAM) if several features are enabled. (So, in this case only hardware serial will work - TX and RX pins)
  - Most Wi-Fi Repeaters produces conflicts and disconnections
  - Mesh Networks are not supported
  - Some Routers of brands Ubiquity and Fritzbox produces conflicts and disconnections
  - If the Wi-Fi router has auto channel it is reliably managed the channel's jump by this core

* 2.4.0:
  - This core has several bugs and produces Wi-Fi disconnections. Do not use.

* 2.4.1:
  - This core has several bugs and produces Wi-Fi disconnections. Do not use.

* 2.4.2:
  - All Tasmota features works
  - Modem Sleep don't works but Tasmota has a CPU dynamic sleep to save energy, so it is not a big issue for this core
  - WEB UI is faster
  - Serial Software exceptions of 2.3.0 are solved
  - Krack Vulnerability is solved.
  - More RAM is available
  - Firmware is a little bigger in size
  - Most Wi-Fi Repeaters produces conflicts and disconnections
  - Mesh Networks are not supported
  - Some Routers of brands Ubiquity and Fritzbox produces conflicts and disconnections
  - If the Wi-Fi router has auto channel, it is not very reliable how it is managed the channel's jump by this core. Use Fixed Channels in the router instead.

* 2.5.0: 
  - This core has some unsolved issues (do not use if no need for) better try latest core/stage
  - All Tasmota features
  - Modem Sleep works to save energy (see [Wiki Energy Saving](https://github.com/arendst/Sonoff-Tasmota/wiki/Energy-Saving))
  - Alexa works
  - WEB UI is fast
  - Serial Software exceptions of 2.3.0 are solved
  - Krack Vulnerability is solved.
  - More RAM is available compared to 2.4.2
  - Firmware is a little bigger in size compared to 2.4.2
  - Most Wi-Fi Repeaters don't produces conflicts or disconnections
  - Mesh Networks are supported
  - Most Routers of brands Ubiquity and Fritzbox don't produces conflicts or disconnections
  - If the Wi-Fi router has auto channel, it is not very reliable how it is managed the channel change by this core. Use Fixed Channels in the router instead.


### How To Change Core in Atom & PlatformIO
Locate the platformio.ini file in the project directory of TASMOTA and delete the `';'` in front of the core you want and add `';'` to the rest of core options

```
[core_active]
; Select one core set for platform and build_flags
;platform                  = ${core_2_3_0.platform}
;build_flags               = ${core_2_3_0.build_flags}
platform                  = ${core_2_4_2.platform}
build_flags               = ${core_2_4_2.build_flags}
;platform                  = ${core_2_5_0.platform}
;build_flags               = ${core_2_5_0.build_flags}
;platform                  = ${core_stage.platform}
;build_flags               = ${core_stage.build_flags}
```


## Relay clicks/LED flashes at 1 sec interval
This indicates that the ESP-8266 did not get flashed properly. In this case it will toggle all it's pins at 1 sec intervals

## Running out of memory
This typically shows up in the device working when it first starts up (hitting the button toggles the relay), but some time later it either reboots or some function won't work.

For example, you can't load the module configuration page.

The only fix for this is to recompile the firmware and disable features you don't need.

Known large features are web server and TLS, but other things to consider disabling if you don't need them are emulation support, Domoticz support, WS8212 support

A 512K firmware binary size is a good "target" and rule of thumb for allowing future OTA firmware updates. Flashing over the air (OTA) requires that there is enough free program memory available to upload the new firmware along with the existing copy before the old copy is deleted. If your firmware binary is larger than the available free program memory, you can replace the existing firmware with a minimal functionality version of Tasmota (roughly 375K). This leaves enough free in the 1024K program memory for the final copy of the firmware (i.e., larger than 512K).

Flashing Tasmota makes it simpler to update to newer versions because it is built for OTA upgrades. In fact, if the new firmware is larger than the available free memory, Tasmota's OTA process will, automatically, first replace the existing firmware with  "minimal" to then have enough space to put the new firmware in.

If one is loading firmware only via the serial interface (i.e., wired), then theoretically you could load firmware as large at the program memory size. since you can erase the flash and then fill it to the rim with the new firmware. But then you'd be left with performing upgrades by having to have physical access to the device each time.

## Config problems (can cause boot loops, items set in my_user_config to not appear, etc)

By default, this firmware tries to preserve the existing config (to support automated updates via OTA upgrades), but various things can happen that cause the existing config to be a problem.

When you change the settings in the code, that doesn't directly change the settings on the running machine when you load it. What happens is that when it boots up, the firmware looks to see if it has a valid config (is it an upgrade to an older Tasmota version), and if the CFG_HOLDER value is in the right place,it assumes that the existing config is valid. If it doesn't find the right value, it assumes that this is not an upgrade and takes the compiled-in config data and writes it out to the config area.

There are multiple ways to force the config to what's set in my_user_config to recover a system.

1. hold button1 down for 40 seconds
2. issue a reset command (``reset 1`` via the web console, ``/cmnd/sonoff/reset 1`` via mqtt)
3. change the value of CFG_HOLDER in my_user_config and re-flash the device (CFG_HOLDER is a 0xYYYYDDMM setup. Just change it to today. Any future updates should not be hindered by that).

### CFG_HOLDER explained
**In short**: The CFG_HOLDER is the place where the config is stored on your device. The device checks if a config is saved in this CFG_HOLDER (value from the my_user_config.h) and always loads this if exists.
=> won't load new applied configs in your my_user_config.h

To get the new config on your device, you need to change the CFG_HOLDER.
BUT: You should always try to stay on the default CFG_HOLDER, to reach this, you need to flash two times

- change your config in the my_user_config.h or better user_config_override.h
- change the CFG_HOLDER +1 or -1 is enough (e.g. 0x20161208)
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
- or use the [Management](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#management) command `Reset 1` or `Reset 2` after changes in your _my_user_config.h_/_user_config_override.h_ without the need to double reflash your device and/or double change your CFG_HOLDER value:
  - change values in _my_user_config.h_/_user_config_override.h_
  - leave CFG_HOLDER as is
  - start your device and push command `Reset 1` or `Reset 2`


## Update over WebUI not working
If you try to update the Tasmota FW over the WebUI and get the message

> Upload Failed   
> Upload buffer miscompare

You forgot to upload a minimal version first. This is necessary because there is no free space on the flash chip for the new firmware

- Upload a minimal firmware first
- Upload the new firmware   


Read this: 
- [Functionality vs Firmware size vs OTA](Upgrade#functionality-vs-firmware-size-vs-ota)
- [OtaMagic](What%27s-New#otamagic)
- [#2660](../issues/2660)


## Flashing Issues

**FIRSTLY: NEVER EVER FLASH WITH 5V!**
If you did, your device may be damaged and cannot be flashed. Best way to figure it if your device is broken now, try another device to be sure your connection and flashing is working.


Following are the most known flashing issues:

Double check if you connected the device correct to the FTDI. Almost every Sonoff Device need to have RX to TX and TX to RX. Check the Wiki for your device for the correct connection.

Another common problem are the jumper cables from the FTDI to the Device. Try another cable if you keep getting connection errors or check the cables for connectivity. Most of them are made cheap in China and it happens quite often that those cables does not have good connection because of bad crimping or broken copper lines in them.

Be sure to use a USB DATA Cable and not a cheap loading cable for mobile phones for the connection from the FTDI to your computer. If you are unsure, just try another USB Cable. The Data Cables are often thicker than the normal loading cables.

Another problem can be the connection of GPIO0 and GND. Be sure to press the Button ( not all devices have a button for GPIO0 -> GND ) correctly, you must "feel" a click. If your device does not have a button, be sure to get a save GND connection. You can also use a ground Pin on your FTDI Flasher, it doesn't matter where you get the GND from.

If you still fail flashing or the progress interrupts, it could be that your PC (mainly MacBooks, Notebooks, Raspberry/Arduino or USB HUBs) have a too low power output (Ampere). Try another PC or try to use a USB Hub with an external Power Supply.
   
Use the correct FTDI driver. You can find them here:
[D2XX Direct Drivers](http://www.ftdichip.com/Drivers/D2XX.htm)
Check the number on your FTDI Flasher to get the correct driver.

If the flash completes successfully, but you get a hash mismatch (esptool.py error message `A fatal error occurred: MD5 of file does not match data in flash!` ensure that your 3.3v current is sufficient. Workarounds include using a dedicated _bread board power supply_ or using the 3.3v output of an additional microcontroller. If using an additional power supply (or microcontroller) to power the device to be flashed, be sure to use a common ground for the power supply, the device to be flashed and the programmer.

Hints:
- If esptool.py stops at "Uploading stub...", use --no-stub 


Only Sonoff 4CH V2.0:
Testing with two different (fairly new) FTDI boards and two new (Purchased 28/06/2017) Sonoff 4CH v2.0 and the Sonoff Dual v2.0 boards I found that I was getting errors uploading sketches i.e. "warning: espcomm_sync failed" basically a lack of communication between the two devices.

I found that the problem in both Sonoff's was that instead of the FTDI Sonoff cross-over TX->RX and RX->TX I had to do 
TX->TX RX->RX this then allowed me to upload the sketch.


### Flashing is failing under MacOS High Sierra. ref: [#957](https://github.com/arendst/Sonoff-Tasmota/issues/957#issuecomment-338779258)

1. Install the VCP drivers for Mac from the FTDI website : http://www.ftdichip.com/Drivers/VCP.htm
2. After install, reboot (it does not work if you do not reboot).
3. After reboot, plug the FTDI USB/serial converter. Accept the security alert from MacOS.
4. Restart the flash process. It works!


## Esptool/Flashing 'Timed out waiting for packet header'
    %USERPROFILE%.platformio\python27\Scripts>esptool --port COM12 write_flash --flash_mode dout --flash_size 1MB 0x0 
    firmware.bin
    esptool.py v2.1
    Connecting....
    Detecting chip type... ESP8266
    Chip is ESP8266
    Uploading stub...
    Running stub...
    Stub running...
    Configuring flash size...
    Compressed 475008 bytes to 327693...
    Writing at 0x00008000... (14 %)
    A fatal error occurred: Timed out waiting for packet header
Maybe because of: https://vilimpoc.org/blog/2016/05/03/esptool-ck-esp8266-and-ftdi-bug-hunting/

## esptool usage
Erasing flash can also solve issues with unbootable unstable systems.
Using the latest esptool supported by espressif makes this process "rather" easy.

1. Go to https://github.com/espressif/esptool and read the README.md regarding installing esptool which comes down to
  - Install python 2.7.x for your operating system from https://www.python.org/
  - Open a command prompt and install pyserial with command<br/> ``pip install pyserial``
  - Install esptool with command<br/> ``pip install esptool``
2. Erase Flash 
  - Connect your device to a known serial port (say COM5)
  - Hold the push button and apply 3V3 power to the device from the USB/serial connecting device (ie FTDI)
  - Erase the complete flash with command<br/> ``esptool.py --port COM5 erase_flash``
3. Load Tasmota into a device with command<br/> ``esptool.py --port COM5 write_flash -fs 1MB -fm dout 0x0 sonoff.bin``

## PlatformIO + esptool
With the Command Prompt execute:
1. cd %USERPROFILE%\\.platformio\python27\Scripts\
2. pip install pyserial
3. pip install esptool

After this you can use the same commands as above:
1. esptool --port COM5 erase_flash
2. esptool --port COM5 write_flash --flash_mode dout --flash_size 1MB 0x0 firmware.bin


## Disconnects and Reconnects

If the serial debugger shows repeated messages like this -
```
02:32:54 MQTT: tele/MYSONOFF/LWT = Online (retained)
02:32:54 MQTT: cmnd/MYSONOFF/POWER = 
02:32:55 MQTT: Attempting connection...
02:32:56 mDNS: Query done with 0 mqtt services found
02:32:56 MQTT: Connected
```
or your mosquitto log shows messages like this -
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
Then you have more than one device connected with the same client_ID. Its important that each device has a unique client_ID, not just PROJECT

## Device keeps restarting ( after changing Config over MQTT )
If you changed the config (device configuration) over MQTT, the command can fail and due a bug in the HA the command is repeatedly sent, causing the device to restart.

Hint:
The restart is normal if you change something at the device configuration.

FIX:
You need to clear the retain messages of your HA/Broker/MQTT Server.

Read also:
- [#2140](https://github.com/arendst/Sonoff-Tasmota/issues/2140)
- [#2658 (comment)](https://github.com/arendst/Sonoff-Tasmota/issues/2658#issuecomment-387112217)
- [#2716](https://github.com/arendst/Sonoff-Tasmota/issues/2716)
      
# Troubleshooting Tools
## Logs
The logs are available via syslog, the web console, or the serial port.

The default logging level is set in my_user_config* and is set separately for each log destination
The higher the log level is set, the more information is logged.

### Syslog
If you have a Linux system around (say a Pi), it is probably running syslog already and you just need to configure it to listen on the network.

On systems running rsyslog (most linux distros), edit the file /etc/rsyslog.conf. Adding (or uncommenting) the following lines will probably start making the logs show up in some file under /var/log

$ModLoad imudp
$UDPServerRun 514

### Web Logs
These show up on the web console (http://device/cs)
   
### Serial Logs
WARNING, on sonoff POW you cannot be connected to the serial port while the device is connected to mains power. You can still collect the logs, but only when powering it via your serial connection
The sonoff dual uses the serial port to control the relays, so serial logging interferes with the relay control

Through either a terminal program or the android serial monitor, set the baud rate to 115200 and disable hardware flow control and you will see the logs

### Crashdumps
If the ESP8266 crashes, it frequently dumps information about the crash out the serial port, so the process listed above to see serial logs can provide extremely useful information
These show up on the web console (http://device/cs)
