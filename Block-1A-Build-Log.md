### [Lumenier Danaus Airframe Build Layout](http://goo.gl/k1WsEN) 

<a href="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-front.jpg"><img src ="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-front.jpg" height="400" width="400" /></a>

Here we go, my first build log (Please excuse the missing information and pictures)...

The available internal height of the airframe is 35mm, too tight for mounting the [PixRacer Flight Controller](https://goo.gl/m4S5s4) and the [APC4 Power Distribution Board ](http://goo.gl/4T0shr) stacked in the center of the frame with good RF noise and vibration isolation.  After much navel contemplation, the PixRacer will be mounted inside center and the APC4 will be mounted inside back third of the airframe.  This will allow the [[Block-4]] Companion Computer to be mount on the top.

Given the internal mounting of the flight control and power distribution boards and size of the [Lectron Pro 3500mAh Battery](https://goo.gl/rn8Ira).  The [Lumenier Mini 20A ESCs](http://goo.gl/JmXfF6) will be mount on bottom side of the motor arms, while the battery will be strapped to the center bottom of the airframe. The 28mm height of the Lectron Pro 3500mAh Battery will require replacement of the the stock Danaus landing pegs with 50mm standoffs.

First up is the Power Subsystem...

### Wiring up the Power Subsystem 

Since this is first of at least 5 builds of the [Rocket Drone Project](https://github.com/rocket-drone/rocket-drone.github.io/wiki), the power subsystem will be built using bullet connectors for power distribution, this will allow easy replacement various components.  Due to conductivity for the carbon fiber airframe and a mismatch between the standardized 36x36mm electronics boards, plastic gift cards will be used for various custom mounting solutions. 

> A special shout-out to Ed of [Experimental Airlines](https://goo.gl/3ZPcft) for demonstrating the incredible usefulness of the ubiquitous gift card. Ed has made scratch building both accessible and the art of the doable.

#### Parts and Supplies:

* 1 x [APC4 Power Distribution Board (PDB)](http://goo.gl/4T0shr)
* 4 x [20A ESC](http://goo.gl/JmXfF6)
* 4 x [3.5mm Female Bullet](http://goo.gl/Zl1Vsa)
* 4 x [3.5mm Male Bullet](http://goo.gl/Zl1Vsa)
* 1 x [XT60 Male](http://goo.gl/6DXcqD)
* 2 x [36x36mm Custom Mounting Plate](https://goo.gl/Gm456u)
* 4 x [6MM Male/Female Nylon Space M3](https://goo.gl/jolzuT)
* 4 x [M3 Nylon Nuts](https://goo.gl/jolzuT)
* 4 x [M3 Nylon Screws](https://goo.gl/jolzuT)
* [12 Gauge Silicone Wire Red & Black](https://goo.gl/J3nmXB)
* [14 Gauge Silicone Wire Read & Black](https://goo.gl/d30mEI)
* [Heat Shrink Tubing](https://goo.gl/HI2JzF)
* [Reynolds Wrap Heavy Duty Aluminum Foil](https://goo.gl/5ethjK)
 
#### Steps

   ![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1a-build/rd-b1a-1.jpg)

1. Cut and drill custom mounting plates from plastic ID card. Cards break cleanly using a straight edge and box knife to score the card. A [36x36mm template](https://raw.githubusercontent.com/rocket-drone/rocket-drone.github.io/master/docs/36x36-board.dxf) can be found here.

2. Laminate aluminum foil and mounting plates using [3M Super77](https://goo.gl/RWsA6N).

3. Remove ESC Power leads as they is not required.

4. Cut, strip and tin red and black 12 gauge battery wires.

5. Cut, strip and tin 2 pair red and black 14 gauge PDB to ESC wires.

6. Strip and tin ESC power wires.

7. Solder 3.5mm Male Bullet and the red leads of two ESC. Repeat for the black leads. Repeat for the other pair of ESCs.

8. Solder 3.5mm Female Bullets to to 14 gauge PDB-ESC wires.

9. Solder male XT60 to 12 gauge battery wire, heat shrink tubing to XT60 terminals.

10. Solder 14 gauge PDB-ESC wires and 12 gauge battery wires to PDB.

11. Mount PDB to laminated mounting plates using nylon standoffs.

### Mount Power and Propulsion Subsystems

As discussed previously, the APC4 Power Distribution Board will be mounted on the bottom, inside back third of the airframe while the ESCs will be mount bottom of the motor arms.

#### Parts and Supplies

*  1 x Power Subsystem
*  4 x [Lumenier RX1806-14 2300Kv Motor](http://goo.gl/aWV0FK)
*  1 x [Danaus Bottom Plate](http://goo.gl/GOGAQL)
* 16 x [M2 5mm Button Head Screws](http://goo.gl/S2Cwfr)
* 20 x [M3 35mm Aluminum Spacers](http://goo.gl/Xur0HR)
* 24 x [M3 5mm Button Head Steel Screw](http://goo.gl/88d4Yl)
*  4 x [M3 50mm Black Hex Standoffs](http://goo.gl/BfGjkA) 
*  6 x [4" Plastic Cable Zip Tie](https://goo.gl/Od7vtP)
* [Scotch Extreme Mounting Tape](https://goo.gl/HI9WVG)
* [Loctite Blue Thread Locker](https://goo.gl/Wolnoy)

#### Steps

1. Mount 35mm aluminum frame spacers on air side of the bottom (Optionally use Loctite).

2. Mount 50mm landing standoffs on ground side of the bottom plate (Optionally use Loctite).

3. Mount APC4 to bottom plate using double sided foam tape and 2 zip ties.

   ![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1a-build/rd-b1a-4.jpg)

4. Thread ESCs to underside of bottom plate, mount with double side foam tape.

   ![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1a-build/rd-b1a-5.jpg)

5. Mount motors to arm with M2 screws (Optionally use Loctite).

6. Test motor spin direction. Left front and right rear turn clockwise while right front and left rear turn counter-clockwise.

7. Collect ESC wires and zip tie to motor arm.

   ![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1a-build/rd-b1a-6.jpg)

### Assemble Flight Control Electronics and Telemetry

Next up is the Flight Control and Telemetry subsystems. The [PixRacer Flight Controller](https://goo.gl/huHTjC) requires vibration isolation for good performance of the on-board accelerometer and damping the for barometer.  [Kyosho Z8006 Zeal Vibration Absorption Sheet](https://goo.gl/FzY6tg) in conjunction with a [custom mounting plate](https://raw.githubusercontent.com/rocket-drone/rocket-drone.github.io/master/docs/36x36-board.dxf) will be used isolate the PixRacer from the airframe.  A small piece of open cell weather stripping will be used to dampen the barometer.

The [FrSky X4R-SB Radio Receiver](http://goo.gl/3LJIN5) can provide RX RSSI measurements 100mil jumper wire soldered to a pad on the X4R-SB. See this [pdf](https://github.com/rocket-drone/rocket-drone.github.io/blob/master/docs/X4R-X4RSB.pdf) for more information. A custom mounting plate will be used interface between the airframe and the receiver via double sided foam tape.  

A custom cable S.Port cable must be assembled with the following pinout:

| PixRacer FrSky Port | X4R-SB S.PORT | Connection |
| ------------------- | ------------- | ---------  |
|                 VCC | +             | No Connect |
|                 GND | -             | Connect    |
|                 TX  | S.Port        | Connect    |
|                 RX  | S.Port        | Connect    |
|                     | AIN           | No Connect |

See [PX4 H/W Wiring](http://px4.io/docs/hw-wiring-diagrams) and this [thread](http://diydrones.com/profiles/blog/show?id=705844%3ABlogPost%3A2170634&commentId=705844%3AComment%3A2187663&xg_source=activity) for more information.

The PixRacer switch and buzz will mounted to the rear of airframe using a custom plate and zip ties.

The [Telemetry Transceiver](http://goo.gl/T29Mhe) will be mounted on the top-side of the airframe using double mounting tape.

#### Parts and Supplies

* 1 x [PixRacer](http://goo.gl/QrF1Lz)
* 1 x [8GB Micro SDHC Card](https://goo.gl/Uht4ad)
* 1 x [MAVESP8266 WIFI ADAPTOR](http://goo.gl/jBwDSS)
* 1 x [FrSky X4R-SB](http://goo.gl/a5qUt6)
* 1 x [PixRacer 150mm OSD Cable GH(4) TO (SEPARATE 2.54MM FEMALES)](http://goo.gl/Hv4nK1)
* 1 x [FrSky S.Port Cable](http://goo.gl/a5qUt6)
* 1 x [PixRacer Buzzer/Switch Cable](http://goo.gl/Iz7MNA)
* 4 x [6MM Male/Female Nylon Space M3](https://goo.gl/jolzuT)
* 4 x [M3 Nylon Nuts](https://goo.gl/jolzuT)
* 4 x [M3 Nylon Screws](https://goo.gl/jolzuT)
* 1 x [1x1" Open Cell Weather Stripping](https://goo.gl/aXFwDQ)
* 2 x [36x5mm Kyosho Zeal Strips](https://goo.gl/FzY6tg)
* 1 x [Breadboard Jumper Wire Male/Male](https://goo.gl/3YtNlS)
* 2 x [4" Plastic Cable Zip Tie](https://goo.gl/Od7vtP)

#### Steps

1. Cut and drill custom mounting plates from plastic ID card. Cards break cleanly using a straight edge and box knife to score the card. A [36x36mm template](https://raw.githubusercontent.com/rocket-drone/rocket-drone.github.io/master/docs/36x36-board.dxf) can be found here.

2. Attach PixRacer to custom mounting plate use M3 nylon standoffs, screws and nuts.

3. Cut 2 36x5mm Zeal anti-vibration strips and attach to custom mounting plate with PixRacer (sorry no photos).

    ![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1a-build/rd-b1a-7.jpg)

4. Carefully remove paper from X4B-SR receiver.  Cut jumper wire to wrap down the long side to the receiver.

5. Strip and tin the cut end of the jumper wire. Solder to the RSSI pad of the X4R-SB.

6. Strip and tin PixRacer 150mm OSD Cable, remove AIN and + pin from the FrSky S.Port Cable. Solder cable wires per table above.  Cover with heat shrink tubing. Sorry no pictures.

   ![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1a-build/rd-b1a-8.jpg)

7. Cut out custom mounting plate for the X4B-SR. Attach custom telemetry cable and zip tie receiver to the plate.

8. Cut out custom mounting plate for this PixRacer Buzzer and Switch cable. Attach the cable and loosely zip the ties

   ![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1a-build/rd-b1a-9.jpg)

### Integrate Airframe

Time to complete the RD-B1A build...

Unfortunately interface between the [Lumenier RX1806-14 2300Kv Motor](http://goo.gl/aWV0FK) and the [GWS 5x3x3 Propellers](http://goo.gl/4JrqYV) wrong.  The RX1806-14 have an integrated M5 propeller mount while the GWS props have an M3 hub.  Using [Gemfan 5x3x3 Propellers](http://goo.gl/OGoFR5) instead.

#### Parts and Supplies

*  1 x Completed RD-B1A bottom plate airframe with integration Power and Propulsion Subsystems 
*  1 x [Danaus Top Cover Plate](http://goo.gl/jXztkQ)
*  1 x [Danaus Camera Plate (CF)](http://goo.gl/btPYw3)
*  1 x PixRacer Hardware Assembly
*  1 x Modified FrSky X4R-SB Receiver Assembly
*  1 x [HolyBro Telemetry Transceiver 500mW 913MHZ](http://goo.gl/3LJIN5)
*  1 x PixRacer Buzzer/Switch Assembly
*  1 x [PixRacer 150mm Power Cable GH(6) TO GH(6)](http://goo.gl/zoYFSR)
*  1 x [PixRacer 150mm  PPM/SBUS RC Input Cable](http://goo.gl/uO1mFZ)
*  1 x [PixRacer 150mm GPS Cable For 3DR GPS+MAG](http://goo.gl/uGTJBM)
*  1 x [45/90 Degree Rx Antenna Tube Mount](http://goo.gl/ihjeUL)
*  1 x [Lumenier Lipo Battery Strap](http://goo.gl/UbsiQo)
*  2 x [Gemfan 5x3x3 CW Propellers](http://goo.gl/OGoFR5)
*  2 x [Gemfan 5x3x3 CCW Propellers](http://goo.gl/OGoFR5)
*  4 x [M5 Aluminum Low Profile Lock Nut](http://goo.gl/Y6KdoY)
* 20 x [M3 5mm Button Head Steel Screw](http://goo.gl/88d4Yl)
*  6 x [4" Plastic Cable Zip Tie](https://goo.gl/Od7vtP)
* [Scotch Extreme Mounting Tape](https://goo.gl/HI9WVG)

#### Steps

1. Thread battery strap into the middle of the airframe bottom plate.

2. Mount PixRacer Assembly on top-side of the airframe bottom plate centered on 30x30mm M3 holes.

3. Attach power cable between APC4 and PixRacer.

  ![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1a-build/rd-b1a-10.jpg)

  ![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1a-build/rd-b1a-11.jpg)

4. Create 900Mhz telemetry cable by carefully remove 4 pin DF13 connector from GPS cable by lifting retaining tabs using a sewing pin. Insert wires in the 6 pin DF13 in the matching locations.

5. Attach telemetry cable to the PixRacer Telemetry Port 1.

6. Attach the PPM/SBUS RC Input Cable to the RC In Port.

7. Attach ESC PWM control lines to the PixRacer PWM output pins. Front right ESC to channel 1, back left to channel 2, front left to channel 3 and back right to channel 4. 

8. Mount the PixRacer Buzzer/Switch Assembly on the rear M3 aluminum standoffs

   ![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1a-build/rd-b1a-18.jpg)

9. Mount the Telemetry Transceiver to back top-side of the airframe top plate with double-sided mounting tape.

10. Mount the FrSky X4R-SB receiver to the front bottom-side of the airframe with doubled-sided mounting tape.

11. Mount the RX Antenna Tube Mount to the front top-side of the airframe top plate with double-side mount tape. Thread the X4R-SB antennas into the mounting tubes.

12. Attach telemetry cable Telemetry Transceiver.

13. Attach the PPM/SBUS RC Input Cable X4R-SB S.Bus port and RSSI pin.

14. Attach the custom FrSky Telemetry cable to the PixRacer FrSky port.

15. Attach airframe top-plate to bottom-plate with M3 5mm screws (optionally use Loktite).

16. Cleanup cabling by zip tying cables to frame.  Leave some slack near the PixRacer so not to introduce coupled vibrations.

  ![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1a-build/rd-b1a-13.jpg)

16. Balance propellers.

17. Attach propellers, front left and rear right CW and front right and rear left CCW, using M5 Aluminum Low Profile Lock Nuts.

   ![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1a-build/rd-b1a-19.jpg)