### Overview

Reliable communications between the aircraft and ground control subsystem is a critical link in a Unmanned Aerial System (UAS).  The Air/Ground Communications Subsystem (AGCS) should support:

* Manual Flight Operations (Traditional RC TX/RX control).
* Real-time subsystem status and performance streaming (Telemetry).
* Bi-direction real-time mission planning status and updates.
* Emergency Fail-safe operations and overrides.

###  RD-B1 Frequency Allocation

There are 3 commonly used [ISM](https://en.wikipedia.org/wiki/ISM_band) RF bands in the United State are: 900 MHZ, 2.4 GHZ, and 5.8GHZ.

#### 900MHZ

The 900MHZ band will be used for bi-directional telemetry and mission control.  The 3DR Telemetry Radio base with [SiK](https://github.com/Dronecode/SiK) firmware will be used.  The [HolyBro FPV Radio Telemetry Set](http://www.holybro.com/product/15) based [HopeRF HM-TRP](http://www.hoperf.com/data_link/HM-TRP.html) has the following features:

* Interchangeable air and ground modules
* Micro-USB port
* -117 dBm receive sensitivity
* 915 or 433 MHz
* 6-position Molex connector
* 500 mW maximum output power (adjustable)
* SMA connector
* 2-way full-duplex communication through adaptive TDM
* UART interface (Up to 115200kbps)
* Transparent serial link
* MAVLink protocol framing
* Frequency Hopping Spread Spectrum (FHSS)
* Configurable duty cycle
* Error correction corrects up to 25% of bit errors
* Open-source SIK firmware
* Configurable through Mission Planner and APM Planner
* Supply voltage: 3.7-6 VDC (from USB or Molex connector)
* Transmit current: 500 mA at 27 dBm
* Receive current: 25 mA

#### 2.4GHZ Band

The 2.4GHZ band will be used for manual flight operations (MFO) and emergency fail-safe operations (EFSO). Optionally bi-directional telemetry will be available in this band.

##### Radio Control 

The MFO subsystem is based on the [FrSky Taranis X9D Plus Transmitter](http://www.frsky-rc.com/product/pro.php?pro_id=137) transmitter and the [FrSky X4RSB 3/16ch Telemetry Receiver](http://www.frsky-rc.com/product/pro.php?pro_id=135).

The specifications for the X4RSB are:

|                         | Description                  |
| ----------------------- | ---------------------------- |
| Dimension               | 40x22.5x6mm (L x W x H)      |
| Weight                  | 5.8g                         |
| Operating Range         | full range (>1.5km)          |
| Operating Voltage Range | 4.0~10V                      |
| Operating Current       | 100mA@5V                     |
| Number of Channels      | 16Ch                         |
| Ports                   | SBUS, S.PORT, 3ch PWM, RSSI* |
| Protocol                | ACCST                        |
**Need hardware modification*

##### Wifi Telemetry

The [PixRacer V1](http://www.auav.co/product-p/xr-v1.htm) is shipped with a [ESP8266 ESP-01 Wifi Module](https://pixhawk.org/peripherals/8266) loaded with custom open source [MavLink ESP8266 Firmware](https://github.com/dogmaphobic/mavesp8266).

* 802.11 b/g/n
* Wi-Fi Direct (P2P), soft-AP
* Integrated TCP/IP protocol stack
* Integrated TR switch, balun, LNA, power amplifier and matching network
* Integrated PLLs, regulators, DCXO and power management units
* +19.5dBm output power in 802.11b mode
* Power down leakage current of <10uA
* Integrated low power 32-bit CPU could be used as application processor
* SDIO 1.1 / 2.0, SPI, UART
* STBC, 1×1 MIMO, 2×1 MIMO
* A-MPDU & A-MSDU aggregation & 0.4ms guard interval
* Wake up and transmit packets in < 2ms
* Standby power consumption of < 1.0mW (DTIM3)

Wifi Telemetry performance will be evaluated during the [Block-1 Testing](https://github.com/rocket-drone/rocket-drone.github.io/wiki/Block-1#block-1-test) phase.

#### 5.8GHZ Band

Is reserved in [Block-1](Block 1), in [Block-2](Block 2) the the 5.8GHZ band will be use for Video transmission.

