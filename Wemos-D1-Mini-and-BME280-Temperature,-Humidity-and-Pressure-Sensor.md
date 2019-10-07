## BME280 Temperature, Humidity and Pressure Sensor (I<sup>2</sup>C)

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/bme280-adafruit-thp-sensor.jpg" align=right width=200>
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/bme280-thp-sensor.png" align=right width=225>

"BME280 sensor, an environmental sensor with temperature, barometric pressure and humidity" See [BME280 Temperature, Humidity and Pressure Sensor](https://www.adafruit.com/product/2652) for more information.

_Note: before the BME280 can be used with Tasmota, make sure it's enabled. To enable it, ensure that the following directive is defined in your `user_config_overrid.h` before you compile and upload Tasmota to your Wemos device._

```
#define USE_BMP   // Add I2C code for BMP085/BMP180/BMP280/BME280 sensor (+4k code)
```


***

Since 2018-10-29 v6.1.2.20 you can use multiple BMP Sensors ([9d981d8](https://github.com/arendst/Sonoff-Tasmota/commit/9d981d83e4dd01376f0b20ac5408bc7470c11600))   

Limit is 2 BMP Sensors and you HAVE TO change the address of one sensor.   
Than connect your Sensor SCL and SDA parallel to the device.  
BME280 address change example:  
<img title="bme280-2nd-address" src="https://user-images.githubusercontent.com/14855001/47621417-e3e4cc80-daf7-11e8-848b-aed744456fc0.png" width="150" height="auto">
 

***

### Connecting the BME280 to a Wemos Mini D1

| Wemos   | BME280 |
|---|---|
|GND   |GND   |
|3.3V   |VCC   |
|D3 (gpio0)   |SDA   |
|D4 (gpio2)   |SCL   |

_If you are using breakout boards which break out pins CSB please ensure that you connect this pin to VCC to ensure that the chip stays in I<sup>2</sup>C mode - This is due to some manufacturers of breakout boards add pull-up resistors to allow for SPI compatibility (some would default to SPI, others to I<sup>2</sup>C)_

_Also connect the SDO pin to GND or VCC to ensure required I<sup>2</sup>C address is used by the chip - Again some manufacturers add resistors to provide external bias but due to them wanting to retain SPI compatibility such pulldown resistors may not be sufficient to ensure that the pin levels are at the correct transition during power-up / reset state._

_Since the chip supports both SPI and I<sup>2</sup>C, but in Tasmota only I<sup>2</sup>C is supported you want to make sure that the chip is in I<sup>2</sup>C mode during reset/power-on and remain in that state during operation otherwise unexpected behaviour may result when the Tasmota firmware polls the chip for sensor data._

### Tasmota Configuration
In the Configuration -> Configure Module page, select the following:
1. **Module Type : 18 Generic**
2. **D3 GPIO0 : 06 I<sup>2</sup>C SDA**
3. **D4 GPIO2 : 05 I<sup>2</sup>C SCL**

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_bme280_config_marked.jpg" width=300>

### Tasmota Main
After reboot of the device the displays temperature, humidity and pressure measured by the BME280.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_bme280_main_marked.jpg" width=300>
<img src="https://user-images.githubusercontent.com/14855001/47621410-cd3e7580-daf7-11e8-91c4-a0db5bc87df5.png" width=300>
<img src="https://user-images.githubusercontent.com/14855001/47621426-fa8b2380-daf7-11e8-8e47-37c76b0c7691.png" width=300>

An example of the SENSOR json:

```yaml
{
    "Time": "2019-09-05T20:04:18",
    "Epoch": 1567706658,
    "Switch1": "OFF",
    "BME280": {
        "Temperature": 24.3,
        "Humidity": 39.5,
        "Pressure": 1022.1
    },
    "PressureUnit": "hPa",
    "TempUnit": "C"
}
```