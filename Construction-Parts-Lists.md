## Parts List

Some changes have been made to this latest version. A new battery design uses two 18650 batteries and a voltage regulator. This latest PCB has an on-board power supply. The original design using a USB charger has been abandoned because the USB charger batteries kept changing size and availability. There is also a version using 18650 batteries that uses a PCB without the on-board voltage regulator.

### Electronic Parts

* TTGO T1 Display. For example : [amazon](https://www.amazon.com/ICQUANZX-T-Display-Bluetooth-Development-Arduino/dp/B07VNG9D52/ref=sr_1_2?dchild=1&keywords=ttgo+t1&qid=1617379750&sr=8-2>)

* Optional TTGO with pre-soldered headers (almost never in-stock though). For example : [cytron](https://www.cytron.io/c-wifi/p-ttgo-t-display-esp32-1.14-display-module-presolder-header) or [amazon](https://www.amazon.com/gp/product/B07DKD79Y9/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

* Voltage regulator if you don’t use the external voltage regulator PCB. This regulator supplies 5A. For example : [amazon](https://www.amazon.com/dp/B088H4J6HB?psc=1&ref=ppx_yo2_dt_b_product_details)

* Rotary encode switch if you don’t use the PCB which includes it. For example : [amazon](https://www.amazon.com/gp/product/B07DM2YMT4/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

* 4 and 3 pin connectors. For example : [amazon](https://www.amazon.com/gp/product/B07GGPQXFC/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) or  [amazon](https://www.amazon.com/gp/product/B075K3M1TB/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) or  [amazon](https://www.amazon.com/gp/product/B075K6N7DF/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

* LED channel, Amazon makes you buy at least 6 of these, maybe somebody sells singles. Black anodized versions are also available if you prefer. You might have to modify the 3D files if different channels are used. This is because the profile size and shape might not be the same as the ones I used. For example : [amazon](https://www.amazon.com/gp/product/B01LL2SLME/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

* WS2812B 144/meter LED strips. For example : [amazon](https://www.amazon.com/WS2812B-Individual-Addressable-144Pixels-Non-Waterproof/dp/B09PBGZMNS/ref=sr_1_6?crid=3TCJI1RL6RGP&keywords=ws2812b+led+strip&qid=1662230247&sprefix=ws2812B%2Caps%2C190&sr=8-6)

* Battery connectors for the 18650 batteries. For example : [amazon](https://www.amazon.com/dp/B07HRWS4W2?psc=1&ref=ppx_yo2_dt_b_product_details) or [amazon](https://www.amazon.com/uxcell-Pairs-Silver-Battery-Spring/dp/B00GN3PN46/ref=pd_sbs_1/142-1216667-1229337?pd_rd_w=uD4iF&pf_rd_p=0f56f70f-21e6-4d11-bb4a-bcdb928a3c5a&pf_rd_r=X010TA5ZTGQYYCX6CNVS&pd_rd_r=a943e503-0ce0-4c5d-bcd4-a775e99611a5&pd_rd_wg=B12FK&pd_rd_i=B00GN3PN46&psc=1)

* LDR (light dependent resistor) for the optional light sensor. Note: this light sensor has not been designed into the current case. If it is wanted a mounting hole will need to be added to the TTGO case. For example : [amazon](https://www.amazon.com/gp/product/B01N7V536K/ref=ppx_yo_dt_b_search_asin_image?ie=UTF8&psc=1)

* Heat sinks for the voltage regulator and inductor coil. Only needed if you buy the PCB direct from pcbway.com and do your own assembly. For example : [amazon](https://www.amazon.com/gp/product/B079FQ22LK/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

* 8mm threaded shaft for spinner handle.

* Various 2mm and 3mm screws to hold things in place.

* Skateboard ball bearings for spinner handle. For example : [amazon](https://www.amazon.com/FKG-608-2RS-8x22x7mm-Skateboard-Pre-Lubricated/dp/B085XTWX1Z/ref=sr_1_3_sspa?dchild=1&keywords=skateboard+ball+bearings&qid=1633234136&sr=8-3-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFDSTAxQzBFUUMyRyZlbmNyeXB0ZWRJZD1BMDE3Nzk3NU1FWkJGV0s4QVlVUyZlbmNyeXB0ZWRBZElkPUEwNTgwMzkyMUZCUEVVNTdTOTUxMiZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=)


### 3D Printed Parts

There are two folders with the 3D file, both 3MF (better than STL), and the Fusion 360 source files are there.

* [With On-Board Voltage Regulator](https://github.com/MartinNohr/MagicImageWand/tree/main/FilesOnBoardVoltageRegulator)

* [Without On-board Power Supply](https://github.com/MartinNohr/MagicImageWand/tree/main/FilesExternalVoltageRegulator)

Here is the list of the 3D Printed Parts :
   
* Battery holder

* Base plate for LED strips, different versions for on-board and external regulators

* Wire/regulator cover for the external voltage regulator

* Power supply base and cover for the PCB without the on-board voltage regulator

* LED strip end protectors

* ARCA tripod clamp

* Battery end sliding cover

* Handle

* TTGO case top and bottom, there are two versions for the two PCB versions

* Knob for rotary dial

* Spinner handle

* Butterfly 3D printed strips for attaching battery case to handle and base plate

### Software and Libraries

The compiled bin file is available on the GitHub entry for this project if you don’t want to collect all these files and compile the code. It can be built with the Arduino IDE, but I personally prefer Microsoft Visual Studio Community version along with the Visual Micro extension for Arduino, which is priced very reasonably. Microsoft Visual Code can also be used with the added Arduino add-in.

Most of the time the latest versions of the libraries will work. Older versions of the software did not work with the latest sdfat, this has been fixed as of version 2.37.

* Arduino IDE, or Microsoft Visual Studio with Visual Micro, or VisualCode set up for TTGO esp32.

* ESP32 support libraries for TTGO T1

* Bodmer’s tft\_espi display library

* FastLED library version 3.5.0

* ESP32Encoder by Kevin Harrington, version 9.1 (10.1 does not compile at this time)

* ArtNetNodeWiFi library, find on GitHub, it needs to be manually installed in the IDE  from the zip file, it is this one: [rstephan/ArtnetnodeWifi](https://github.com/rstephan/ArtnetnodeWifi) do not use the one that the library installer finds from the IDE, Charles Yarnold, it is different

* SdFat by Bill Greiman, optional, only if compile to support >32GB SD cards

* There is a wiki on the site explaining how to get all the libraries for the Arduino IDE
