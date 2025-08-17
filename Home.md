<p align="center">
  <img width="320" src="https://raw.githubusercontent.com/JdaieLin/PiSugar/master/logo.jpg">
</p>

-----

## 🚧 Documentation Migration Notice

We are currently migrating all content from this wiki to our new documentation site: https://docs.pisugar.com

For the latest updates and comprehensive guides, please refer to the new site. This wiki will no longer be updated.

-----


Welcome to the PiSugar wiki!

PiSugar Kitchen begins on developing battery solutions for raspberry pi zero, in what we think is the best way.

We believe we can help pi lovers to achieve their dreams with our knowledge and passion 💯 

Take a look at our products:

* [PiSugar1](https://docs.pisugar.com/docs/product-wiki/battery/pisugar-1)
* [PiSugar2](https://docs.pisugar.com/docs/product-wiki/battery/pisugar2/pisugar-2)
* [PiSugar2 Plus](https://docs.pisugar.com/docs/product-wiki/battery/pisugar2/pisugar-2-plus)
* [PiSugarS Series](https://docs.pisugar.com/docs/product-wiki/battery/pisugar-s-series)
* [PiSugar3 Series](https://docs.pisugar.com/docs/product-wiki/battery/pisugar3/pisugar-3-series)
* [PiSugar Power Manager (Software)](https://docs.pisugar.com/docs/product-wiki/battery/pisugar-power-manager)
* [PiSugar WiFi Config (Software)](https://docs.pisugar.com/docs/useful-tools/pisugar-wifi-config)
* [PiSugar Scripts Example (Software)](https://docs.pisugar.com/docs/product-wiki/battery/pisugar-scripts-example)
* [FAQ](https://docs.pisugar.com/docs/product-wiki/battery/faq)
* [Where to Buy](https://docs.pisugar.com/docs/product-wiki/battery/where-to-buy)

Here are certifications of our products:
[PiSugar Certification](https://github.com/PiSugar/pisugar-documents)


# Function comparison

|                                                     | PiSugar 1     | PiSugarS Series | PiSugar2 Series | PiSugar3 Series  |
|-----------------------------------------------------|---------------|-----------------|-----------------|------------------|
| zero                                                | Compatible    | Compatible      | Compatible      | Compatible       |
| 3A/3B/3B+/4B                                        | Not Support   | Compatible      | Compatible      | Compatible       |
| 5B                                                  | Not Support   | Not Support     | Not Support     | Compatible       |
| Data exchange                                       | Not Support   | Not Support     | I2C             | I2C              |
| Power indicator                                     | LED           | Not Support     | Not Support     | LED              |
| Use while charging                                  | Support       | Support         | Support         | Support          |
| Shut down while charging                            | Not Support   | Support         | Support         | Support          |
| External power-off                                  | Cause restart | Keep working    | Keep working    | Keep working     |
| External power off detection                        | Not Support   | Support*        | Support         | Support          |
| Automatic power on when external power is restored  | Support       | Support         | Support**       | Support          |
| On board RTC                                        | Not Support   | Not Support     | Support         | Support          |
| Timing boot                                         | Not Support   | Not Support     | Support         | Support          |
| Custom button                                       | Not Support   | Support***      | Support         | Support          |
| Button to turn on                                   | Support       | Support         | Not Support     | Support          |
| Button to shut down                                 | Support       | Support***      | Support         | Support          |
| APP & Web UI                                        | Not Support   | Not Support     | Support         | Support          |
| Software watchdog                                   | Not Support   | Not Support     | Not Support     | Support          |
| Start-up watchdog                                   | Not Support   | Not Support     | Not Support     | Support          |


*: Only supported when the automatic power-on function is turned on

**: Two independent power supplies are required

***: Refer to github function description
