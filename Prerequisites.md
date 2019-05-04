To install Tasmota on your device you have to prepare some tools and software.

If your device works with Tuya Smart or Smart Life app it may be possible to flash it with [Tuya-Convert](https://github.com/ct-Open-Source/tuya-convert) without disassembly or soldering and skip directly to [initial configuration](initial-configuration).

## Needed Hardware

<img src="https://user-images.githubusercontent.com/5904370/55688732-43cf8100-597c-11e9-9171-e8f7d975aff4.jpg" width=150 align=right></img>
### Device with an ESP8266/ESP8285 chip
Any [variation](https://en.wikipedia.org/wiki/ESP8266#Espressif_modules) of the [ESP8266 chip](https://www.espressif.com/en/products/hardware/esp8266ex/overview) can be flashed with Tasmota.

### Serial-to-USB adapter with 3.3V power
* [CH340G](https://cdn.sparkfun.com/datasheets/Dev/Arduino/Other/CH340DS1.PDF) is a reliable and very cheap adapter (example [1](https://www.sparkfun.com/products/14050), [2](https://www.aliexpress.com/item/Smart-Electronics-CH340-Module-Instead-of-PL2303-CH340G-RS232-to-TTL-Module-Upgrade-USB-to-Serial/32827321415.html)).
* [FTDI FT232](https://www.ftdichip.com/Products/ICs/FT232R.htm) - these adapters have a lot of fakes in the market so buy only from reliable sources ([example](https://www.sparkfun.com/products/13746)). 
* [CP2102](https://www.silabs.com/documents/public/data-sheets/cp2102-9.pdf) or [PL2303](http://www.prolific.com.tw/UserFiles/files/ds_pl2303HXD_v1_4_4.pdf) - can also work but using an external 3.3V supply might be necessary and thus not recommended for beginners.
* [RaspberryPi](https://github.com/arendst/Sonoff-Tasmota/wiki/Flash-Sonoff-using-Raspberry-Pi) - only for advanced users.
* [NodeMCU](https://en.wikipedia.org/wiki/NodeMCU) and [D1 mini](https://wiki.wemos.cc/products:d1:d1_mini) (Pro/Lite) boards have a micro USB upload port and don't require an adapter.
<img src="https://user-images.githubusercontent.com/5904370/55688731-3f0acd00-597c-11e9-866c-d6ed7658ec4b.png" align=right></img>

***Don't forget to install drivers for your serial-to-USB adapter.***

*Some adapters can be switched between 3.3V and 5V for the data pins, but still provide 5V on the power pin which will fry your device.  You **MUST** make sure both the **data** and **VCC** pins are set for 3.3V.*
### Soldering equipment
To solder you'll of course need a soldering iron, soldering tin and some flux. If you're new to soldering check out some soldering tutorial videos while you're at it.

If you're intimidated by soldering you could get away with holding the headers with jumper wires in the pin holes during flashing but it is not a fool proof process and flashing might fail.
### Jumper wires

You could use any kind of wire but [jumper wires](http://blog.sparkfuneducation.com/what-is-jumper-wire) (also called DuPont wires) are more practical than soldering and desoldering.

### Pin headers<img src="https://user-images.githubusercontent.com/5904370/55688997-a6764c00-597f-11e9-9f5f-cb5c38c21479.png" height=100 align=right></img>
[Pin headers](https://learn.sparkfun.com/tutorials/connector-basics/pin-header-connectors) come in male or female version. Choose according to your jumper wire connectors.
### Computer with Linux, Windows or MacOS
You need a computer with a USB port to upload the firmware to your device and configure it.
### Smartphone
Tasmota installed from a precompiled binary needs to be configured to work with your Wi-Fi network before you can access the Tasmota Web UI. This is usually done by connecting to a Tasmota Wi-Fi Access Point with your smartphone (or tablet or computer with Wi-Fi). 

## Needed Software
### Tasmota firmware
Download a Tasmota binary (.bin) file from [GitHub](https://github.com/arendst/Sonoff-Tasmota/releases) or from the [OTA server](http://thehackbox.org/tasmota/release/). 

- **sonoff.bin** supports most features. **THIS IS THE RECOMMENDED BINARY** 
- **sonoff-BG.bin** to **sonoff-TW.bin** the same features as _sonoff.bin_ with localized language support. *(Note: sonoff-UK.bin is for the Ukrainian language)*
- **sonoff-sensors.bin** enables the same features as _sonoff.bin_ and includes support for additional sensors
- **sonoff-basic.bin** is a stripped down version of the firmware. Built for smaller size.
  >This is the pre-compiled Tasmota binary that comes bundled within the Tuya-Convert package when you install their OTA flashing tool. If you used Tuya-Convert to flash your device, it is strongly recommended to update to sonoff.bin. Otherwise some crucial features (energy monitoring, autodiscovery, etc.) will not work.
- **sonoff-classic.bin** stripped down version but it allows initial installation using either [Wi-Fi Manager](Initial-Configuration#configure-wi-fi), [WPS](https://en.wikipedia.org/wiki/Wi-Fi_Protected_Setup) or [ESP8266 SmartConfig](http://techiesms.com/iot-projects/now-no-need-enter-ssid-name-password-inside-code-esp8266-smart-config/).
- **sonoff-display.bin** built for connecting displays but omits energy monitoring features
- **sonoff-knx.bin** includes [KNX](KNX-Features) support but missing some additional features
- **sonoff-minimal.bin** is a specialised build to subsequently allow OTA uploads. ***This version should NOT be used for initial installation!***

If you're not sure which binary is the right one for you consult the [builds table](Builds) or just start with [sonoff.bin](http://thehackbox.org/tasmota/release/sonoff.bin).

If you're experienced or adventurous, you can download the latest development binary files in the same variants as listed above (available at http://thehackbox.org/tasmota). The latest merged development code is compiled hourly.

### Flashing tool
- [**NodeMCU PyFlasher**](https://github.com/marcelstoer/nodemcu-pyflasher) - easy to use GUI flasher based on esptool.py. (Windows or Mac)
- [**Esptool.py**](https://github.com/espressif/esptool) - the official flashing tool from Espressif. (Requires Python)
- [**Esptool executable**](https://github.com/igrr/esptool-ck) - Esptool in executable form, no Python required. (Windows, Linux or Mac)

Only for Tuya devices:
- [**Tuya-Convert**](https://github.com/ct-Open-Source/tuya-convert) - flash devices that work with Tuya Smart or Smart Life mobile app without disassembly or soldering.

If you want to modify the code or default settings you can use:
- [**Arduino IDE**](Arduino-IDE) - guide to setup and configure Arduino IDE for Tasmota compilation and upload
- [**PlatformIO**](PlatformIO) - guide to setup and configure [PlatformIO](https://platformio.org) for Tasmota compilation and upload
- [**Visual Studio Code**](Visual-Studio-Code) -  guide to setup and configure [Visual Studio Code](https://code.visualstudio.com) with PlatformIO for Tasmota
- [**Atom**](Beginner-Guide---Create-your-own-Firmware-Build) - beginner guide to building Tasmota firmware using [Atom](https://atom.io/)

### Serial terminal
Program that connects to your Tasmota device directly over the serial connection you used to flash it.

This is an optional way to configure your device using [Commands](Commands) and [Backlog](Commands#using-backlog).
* **[Termite](https://www.compuphase.com/software_termite.htm)** - simple terminal for windows
* **[Termie](http://termie.sourceforge.net/)** - open source clone of Termite
* **[Putty](https://www.putty.org/)** - popular client available on every platform
* **[Minicom](https://www.acmesystems.it/minicom)** - one of many Linux terminals

## Other Requirements
### The willingness to tinker and learn
Tasmota is not a commercial product and support is limited. You have to be willing to research and debug problems that might arise.
### MQTT
Tasmota is designed to be controlled and communicate via [MQTT](http://mqtt.org/). To use it to its fullest potential you need an [MQTT broker and client](https://www.hivemq.com/blog/mqtt-essentials-part-3-client-broker-connection-establishment/). 

Read our [wiki article on MQTT](MQTT) for a quick introduction.