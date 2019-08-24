## DS3231 - External RTC (I<sup>2</sup>C)

Tasmota requires that its time be set in order to use timers. Usually, when the device boots, it gets the time and date from an an NTP (Network Time Protocol) server located somewhere on the Internet. When there is no Internet connection, Tasmota is not able to request the current date and time. The DS3231 is an external Real Time Clock (RTC) component used for keeping the time and date set in the device when it cannot establish an Internet connection.

### How to use:
_Note: before the DS3231 can be used with Tasmota, make sure it's software driver is activated. To do so, the `USE_DS3231` compiler directive must be defined in `user_config_override.h`._

```
#define USE_DS3231                          // Enable use DS3231 external RTC , useful when you don't have available Internet. See docs in the source file (+1k2 code)
```

If you use a DS3231 with a different I<sup>2</sup>C address, also include this compiler directive:
```
//  #define USE_RTC_ADDR  0x68                  //you can change the address to the DS3231 RTC address, default is 0x68
```

Once you have specified these compiler directives, compile the firmware and flash the resulting binary on your device. Follow the flashing steps outlined in the wiki.

### Connecting the DS3231 to a Wemos Mini D1

| Wemos   | DS3231 |
|---|---|
|GND   |GND   |
|3.3V   |VCC   |
|D2 (GPIO04)   |SDA   |
|D1 (GPIO05)   |SCL   |

### Tasmota Configuration
In the Configuration -> Configure Module page, select the following:
1. **Module Type : 18 Generic**
2. **D2 GPIO04 : 06 I2C SDA**
3. **D1 GPIO05 : 05 I2C SCL**

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_tsl2561_config_marked.jpg" width=300>

### Testing

Any time your device has an NTP connection, the DS3231 internal clock will be set automatically. _**The first time the RTC is used, you must to have an Internet connection**_. You can use your mobile phone hotspot boot your device in a location where it can get a Wi-Fi connection. From that point forward, the time is stored in the RTC and the device time will be restored from the RTC when there is no Internet connection.

Check that the time is set correctly by inspecting the log in the Console. You should see messages that Tasmota read or wrote the time from and to the DS3231.  Make sure that the time is set correctly _even when you not have Internet connection_.