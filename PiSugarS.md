![1626444088_1_.jpg](https://i.loli.net/2021/07/17/J9rpKcwdjoPXugZ.png)

PiSugar S is designed for pi-zeros like PiSugar 2, but with less functions and convenient UPS settings.
![.2.JPG](https://i.loli.net/2021/06/18/X9Ir1a5gjimQ8lh.jpg)

# Hardware SPECS
* MicroUSB: charging port
* Power Switch
* Start up button
![.main.JPG](https://i.loli.net/2021/06/18/RDC39SuntYbJq1r.jpg)

# Hardware Installation
1. Turn the power switch to off
1. Attach pi-zero's back to the pin side of PiSugarS
1. Tighten the four screws (M2.5) from the pi-side
1. Turn on the power switch and enjoy!

# Auto start up fuction and custom button
### Turn on the fuction swith
> * If the external power is restored during the Raspberry Pi system shutdown, the system will be waked up.
> * If external power supply is available, the SCL pin is low level.Otherwise, it will remain high. 
> * Since SCL is low during the existence of external power supply, I2C communication cannot be used.
> * Because they use the same wake-up pin as the custom button, they interact with each other.

### Turn off the fuction swith

> * Whether the external power supply is connected or not does not affect the SCL pin, and will not wake up the system.
> * Pressing the button will trigger SCL to low level, and if the Raspberry Pi is off, it will wake up the system. If the Raspberry Pi is turned on, it can be used as a custom button. 
> * Because SCL is not continuously pulled down, I2C functions normally.

###  Example script

https://github.com/PiSugar/pisugar-power-manager-rs/blob/master/scripts/PiSugarSButtonActive.sh
#  Battery protection
When the battery voltage is lower than 3V, PiSugar S will shut down immediately. It will not turn on again until the battery voltage up to 3.6V.

Both threshold voltages can be adjusted by rewinding the resistor on the circuit board, but we highly recommand do not modify them, If you really have such demand, please contact us.

# Function comparison
|　|PiSugar 1| PiSugar S| PiSugar S Plus | PiSugar 2| PiSugar 2 Pro|
|----------------------------------------------------------------------------------------|------------------------------|------------------------------|------------------------------|------------------------------|------------------------------|
| zero | Completely compatible| Completely compatible| Compatible | Completely compatible| Compatible |
| 3A/3B/3B+/4B | Not Support| Compatible | Completely compatible| Compatible | Completely compatible|
|Power indicator|LED|Not Support|Not Support|I2C|I2C|
| Use while charging | Support| Support| Support| Support| Support|
| Shut down while charging | Not Support| Support| Support| Support| Support|
| External power-off | Cause restart| Keep working | Keep working | Keep working | Keep working |
| External power off detection | Not Support| Support* | Support* | Support| Support|
| Automatic power on when external power is restored (battery is not exhausted)| Support| Support| Support| Support**| Support**|
| Automatic power on when external power is restored (battery is exhausted)| Support| Support| Support| Support| Support|
| RTC| Not Support| Not Support| Not Support| Support| Support|
| Timing boot| Not Support| Not Support| Not Support| Support| Support|
| Custom button| Not Support| Support*** | Support*** | Support| Support|
| Button to turn on| Support| Support| Support| Not Support| Not Support|
| Button to shut down| Support| Support*** | Support*** | Support| Support|
|Web UI|Not Support|Not Support|Not Support|Support|Support|


*: Only supported when the automatic power-on function is turned on

**: Two independent power supplies are required

***: Refer to github function description

# PCB instructions

   **PiSugarS**

<p>
  <img width="500" title="PiSugar3" src="https://cdn.pisugar.com/img/PiSugar3-1200mah.jpg?imageView2/0/w/800">
</p>

   **PiSugarS Plus**

<p>
  <img width="500" title="PiSugar3" src="https://cdn.pisugar.com/img/PiSugar3-5000mah.jpg?imageView2/0/w/800">
</p>

| Position |  Name   |     Description    |
| :------------------------ | :---------------: | :---------------: |
| 1                     |     GND    |     PiSugar's GND, 0V, all GNDs are connected, if connected to the Raspberry Pi, also directly to the Raspberry Pi's GND      |
| 2                     |     BAT    |     Battery Positive, 3V-4,2V      |
| 3                     |     USB Input    |     Input voltage 4.5V-5.2V      |
| 4                     |     Custom function button    |    See fuction decription bellow       |
| 5                     |     Power switch    |           |
| 6                     |     Auto startup switch    |    See fuction decription bellow       |
| 7                     |     5V Input Pad    |    Connect to USB interface 5V input       |
| 8                     |     Custom Button Pad    |    Trigger custom button function when connected to GND(PAD:1)       |
| 9                     |     Power switch Pad    |    Power om when connected to ON pad(PAD:10)       |
| 10                     |     Power On Pad    |           |
| 11                     |     5V Output Pad    |    Connected to system 5V output, connected to Raspberry Pi 5V       |

# Charging (Same as PiSugar2)
Please use PiSugar's type-c or micro USB port for charging. 

# Notice
Pisugar S pro use I2C SCL gpio to startup the RaspberryPi system, so the automatic startup function and the custom button cannot be used together with I2C communication

# Documents
Please refer to: https://github.com/PiSugar/pisugar-documents
