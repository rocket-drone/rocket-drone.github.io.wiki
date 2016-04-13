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

The 2.4GHZ band will be used for manual flight operations and emergency fail-safe operations.

