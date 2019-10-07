## BME680 Temperature, Humidity, Pressure and Gas Sensor (I<sup>2</sup>C)

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/bme680-gas-pressure-humidity-temperature-sensor.jpg" align=right width=225>
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/bme680-gas-pressure-humidity-temperature-sensor-adafruit.jpg" align=right width=275>

"BME680 sensor, an environmental sensor with temperature, humidity, barometric pressure and gas".

_The BME680 takes those sensors to the next step in that it contains a small MOX sensor. The heated metal oxide **changes resistance** based on the volatile organic compounds (VOC) in the air, so it can be used to detect gasses & alcohols such as Ethanol, Alcohol and Carbon Monoxide, and perform air quality measurements. Note it will give you one resistance value, with overall VOC content, but it cannot differentiate gasses or alcohols._

See [BME680 - Temperature, Humidity, Pressure and Gas Sensor](https://www.adafruit.com/product/3660) for more information.

Buy example:
- [Adafruit](https://www.adafruit.com/product/3660)
- [AliExpress](https://aliexpress.com/item/CFsunbird-BME680-temperature-and-humidity-temperature-pressure-high-altitude-sensor/32852091387.html)

_Note: before the BME680 can be used with Tasmota, make sure it's enabled. To enable it, remove the forward slashes before this line before you compile and upload tasmota to your Wemos device._

```
#define USE_BME680                                // Add additional support for BME680 sensor using Adafruit Sensor and BME680 libraries (+6k code)
```

### Connecting the BME680 to a Wemos Mini D1

| Wemos   | BME680 |
|---|---|
|GND   |GND   |
|3.3V   |VCC   |
|D2 (gpio4)   |SDA   |
|D1 (gpio5)   |SCL   |

### Tasmota Configuration
In the Configuration -> Configure Module page, select the following:
1. **Module Type : 18 Generic**
2. **D2 GPIO4 : 06 I<sup>2</sup>C SDA**
3. **D1 GPIO5 : 05 I<sup>2</sup>C SCL**

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos-bme680-config-marked.jpg" width=300>

### Tasmota Main
After reboot of the device the displays temperature, humidity, pressure and gas measured by the BME680.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos-bme680-main-marked.jpg" width=300>

An example of the SENSOR json is:

```json
{
    "Time": "2019-09-05T20:14:27",
    "Epoch": 1567707267,
    "BME680": {
        "Temperature": 28.0,
        "Humidity": 38.8,
        "Pressure": 1022.5,
        "Gas": 5.08
    },
    "PressureUnit": "hPa",
    "TempUnit": "C"
}
```