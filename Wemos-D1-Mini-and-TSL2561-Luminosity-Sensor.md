## TSL2561 Luminosity Sensor (I<sup>2</sup>C)

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/tsl2561-adafruit-lux-sensor.jpg" align="right" width="225" />
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/tsl2561-lux-sensor-front.jpeg" align="right" width="225" />
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/tsl2561-lux-sensor-back.jpg" align="right" width="225" />


The [TSL2561 luminosity sensor](https://learn.adafruit.com/tsl2561/overview) is an advanced digital light sensor, ideal for use in a wide range of light situations.

Note: To use the TSL2561 with Tasmota you have to enable sensors (e.g., use [sonoff-sensors.bin](http://thehackbox.org/tasmota/sonoff-sensors.bin)).

<BR><BR><BR>
### Connecting the TSL2561 to a Wemos Mini D1
| Wemos   | TSL2561 |
|---|---|
|GND   |GND   |
|3.3V   |VCC   |
|D2 (gpio04)   |SDA   |
|D1 (gpio05)   |SCL   |

### Tasmota Configuration
In the Configuration -> Configure Module page, select the following:
1. **Module Type : 18 Generic**
2. **D2 GPIO04 : 06 I<sup>2</sup>C SDA**
3. **D1 GPIO05 : 05 I<sup>2</sup>C SCL**

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_tsl2561_config_marked.jpg" width=300>

### Tasmota Main
After the device reboots, the home page will display the TSL2561 Illuminance.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_tsl2561_main_marked.jpg" width=300>

_**Note:** If you wish to eliminate `Analog0` from the home page and `A0` from the telemetry messages, create a [template](Templates) for your device set the `ADC0` component to `None (0)` in the [template](Templates) setup._