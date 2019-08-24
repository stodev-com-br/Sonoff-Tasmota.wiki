<img src="https://raw.githubusercontent.com/blakadder/Sonoff-Tasmota/development/tools/logo/TASMOTA_FullLogo_Vector.svg" alt="Logo" />

Alternative open source firmware for [**ESP8266**](https://en.wikipedia.org/wiki/ESP8266) based devices such as [iTead Sonoff](https://sonoff.itead.cc/en/), [Allterco Shelly](https://shelly.cloud) and [many, many more](https://blakadder.github.io/templates).

### Features
<img src="https://user-images.githubusercontent.com/5904370/55973675-661c1400-5c86-11e9-8453-0082bfcd61b6.png" width="200" align="right"> </img>
- Easy [initial setup](initial-configuration)
- Browser based user interface for configuration and control
- Firmware [updates](Upgrading) via OTA or web UI
- [Rules](Rules) and [Timers](commands#Timers) for on device automation
- Control with [web UI](commands#console-in-web-ui), [MQTT](MQTT), [web requests](commands#web) or [serial terminal](commands#serial)
- Easy configuration of devices using [Templates](Templates)
- Connect [components](components) ([switches](Buttons-and-Switches), [sensors](supported-sensors), [displays](displays),...)
- Easy integration in home automation solutions such as [openHAB](https://www.openhab.org/), [Home Assistant](https://www.home-assistant.io/), [Domoticz](http://www.domoticz.com/) and [more](Integrations)
- Wemo and Hue emulation for [Amazon Alexa](Alexa) support
- [KNX](KNX-features) IP protocol support

### How to start
You will need [some tools](Prerequisites) to [prepare](Hardware-preparation) your device for [flashing](Flashing) Tasmota and [connect](initial-configuration) it to your Wi-Fi network and [MQTT](MQTT) broker.

## News
<img src="https://user-images.githubusercontent.com/5904370/55974399-d4ada180-5c87-11e9-99cc-316220bf5e95.png" align="right" width=200></img>

**2019-07-18**

[OTA flash Tasmota on the new Sonoff DIY devices](Sonoff-DIY)
 
**2019-07-06**

[Tasmota v6.6](../releases/tag/v6.6.0) is released. Substantial optimizations to reduce program size, added configurable LED component control and improved LED lights controls, improved Hue emulation support, AWS IoT support and BearSSL TLS, added ADC0 as configurable component in Templates, improved data checking for power monitoring devices, support for Shelly 2.5 and 1PM, optional scripting language alternative to rules

**2019-05-21**

Tasmota development [6.5.0.12](../commit/763118b6265b25d317eabfd60234fb558fded1b2) introduces the feature that Led\<x\> is linked to Relay\<x\> and the [LedLink and LedLinki](status-led#using-ledlink) components which are used to configure the [status LED](status-led) on the device.

**2019-05-15**

200 devices are now listed in the [Templates repository](https://blakadder.github.io/templates), India and Israel devices have their own page.
 
**2019-05-13**

[Shelly 1PM](https://blakadder.github.io/templates/shelly_1PM.html) sensors support is added in 6.5.0.10 development branch. 

**2019-05-06**

Big improvements in lights in 6.5.0.9 development branch. Please report any [issues](../issues) or bugs when found.

**2019-04-15**

Preliminary [Shelly 2.5](https://blakadder.github.io/templates/shelly25.html) support is added in 6.5.0.8 development branch. 

**2019-04-11**

Complete update of the flashing guides, now with pictures.

## Community
See [Discord](https://discord.gg/Ks2Kzd4), [Telegram](https://t.me/tasmota) or [Community Forum](https://groups.google.com/d/forum/sonoffusers) for feedback, questions and troubleshooting.