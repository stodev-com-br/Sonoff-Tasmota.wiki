## AM312 PIR Motion Sensor (single pin)

PIR sensors allow you to sense motion, almost always used to detect whether a human has moved in or out of the sensors range.
> Learn more about [PIR Motion Sensors](https://learn.adafruit.com/pir-passive-infrared-proximity-motion-sensor/overview).

The [AM312](https://www.aliexpress.com/item/GREATZT-Mini-IR-Pyroelectric-Infrared-PIR-Motion-Human-Sensor-Automatic-Detector-Module-AM312-Sensor-DC-2/32924338791.html) is pretty much the same as HC-SR505 but works on 3.3v instead of 5v.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/pir-am312-motion-front.png" width=300>

### Connecting the PIR to a Wemos Mini D1

| Wemos   |PIR  |
|---|---|
|GND   |GND   |
|3.3V   |POWER (VCC)   |
|D5 (gpio14)   |OUTPUT   |

### Tasmota Configuration
In the Configuration -> Configure Module page, select the following:
1. **Module Type : 18 Generic**
2. **D5 GPIO14 Sensor : 09 Switch1**
3. **D6 GPIO12 Relay1 : 17 Relay1**

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_pir_hc-sr501_config_marked.png" width=350>

### Tasmota Main
After reboot of the device the displays the status of relay1 aka switch1.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_pir_hc-sr501_main_marked.png" width=350>