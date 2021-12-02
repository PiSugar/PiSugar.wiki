![1626444088_1_.jpg](https://i.loli.net/2021/07/17/J9rpKcwdjoPXugZ.png)

PiSugar S Plus is the same as PiSugar 2 pro for Raspberry Pi 2/3A/3B/3B+/4B, but with fewer functions and convenient UPS settings.
![.2..JPG](https://i.loli.net/2021/06/18/8RmqKXl9TSYEwtd.jpg)

# Hardware SPECS
* Type-c: charging port, with E-mark support
* MicroUSB: charging port
* PH2.0 Battery Plug
* Start up button
![](https://i.loli.net/2021/06/18/fMsuxLTrcWO4Bto.jpg)

# Features
* Simple Installation: PiSugar style, power from the back!
* Battery Plug: You can switch lithium battery by yourself
* 3A Battery Output: meet the requirement of RPI 4B and more power-consuming scenarios
* GPIO button: It can trigger the device to turn on while it is turned off, and it can be used as a custom button after turning on (when the automatic power-on function is turned off)

# Hardware Installation
1. Turn the power switch to off
1. Attach pi-zero's back to the pin side of PiSugar S Plus
1. Tighten the four screws (M2.5) from the pi-side
1. Turn on the power switch and enjoy!

# Auto start up fuction
### Turn on the fuction swith
> * If the external power is restored during the Raspberry Pi system shutdown, the system will be waked up.
> * If external power supply is available, the SCL pin is low level.Otherwise, it will remain high. 
> * Since SCL is low during the existence of external power supply, I2C communication cannot be used.
> * Because they use the same wake-up pin as the start button, they interact with each other.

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
| Automatic power on when external power is restored (battery is not exhausted)| Not Support| Support| Support| Support**| Support**|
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

# Charging (Same as PiSugar2 Pro)
Please use PiSugar's type-c or micro USB port for charging. 

# Welding interface
Some welding interfaces are reserved on the PCB to facilitate expansion according to their own needs
![](https://cdn.pisugar.com/img/PiSugarSPlus.jpg)

BTN: Expandable button, default low voltage, will trigger raspberry pie startup when the voltage is pulled high

CTRL, ON, OFF: Expandable switch. When CTRL is connected to ON, power on. When CTRL is connected to OFF, power off.

VIN, GND: Extended input power supply. Any 5V power supply can be used as input. Max voltage is 5.6V, exceeding this limit may cause permanent damage

# Documents
Please refer to: https://github.com/PiSugar/pisugar-documents
