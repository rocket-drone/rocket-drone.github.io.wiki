# Airframe, Propulsion, Flight Control and Telemetry

To build a small, agile platform for experimenting with autonomous indoor/outdoor aerial robots we need an easy to build airframe with ample space for equipment including:

* Power Management
* Propulsion Management
* Flight Control and Management
* Remote Manual Control and Override
* Data and Video Telemetry
* Position and Velocity Sensors
* SLAM and Trajectory Planning Sensor/Compute Suite

> WOW This is a lot of equipment, No way....

The Block-1 aircraft designated RB-B1A be used as a platform for integrating airframe, propulsion, flight control and telemetry subsystems.  Key focus areas are:

* Airframe to subsystem interfaces (i.e. build techniques)
* Aircraft to Manual Flight Control integration (Transmitter Set-up)
* Aircraft to Ground Station Integration (PC Telemetry Collection)

RB-B1A testing will determine baseline:

* Minimum Flight Weight (MFW): including Propulsion, Flight Control and Telemetry.
* Flight Control Tuning: Proportional, Integral, Derivative Gain set-up.
* Max Hover Time: Accuracy limited by manual flight control.
* Max Vertical Climb Rate: Accuracy limited by manual flight control.

### Airframe Subsystem

Since we want a small (250mm class Quad-Rotor) indoor/outdoor platform, a propeller/human/house protection system seems like a good idea. Propeller protection is integrated into the [Lumenier Danaus](http://www.lumenier.com/products/multirotors/danaus) airframe.

<a href="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-angle-top.jpg"><img src ="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-angle-top.jpg" height="200" width="200"/></a>
<a href="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-front.jpg"><img src ="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-front.jpg" height="200" width="200" /></a>
<a href="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-back.jpg"><img src ="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-back.jpg" height="200" width="200" /></a>

According the Lumenier the Danaus:

* Frame Plate Thickness: 1.6mm
* Airframe: 205g (with PDB, landing gear and hardware)
* All up Weight (AUW): ~580g (includes all flight electronics and FPV gear).

Given all the electronics need for indoor/outdoor flight RB-B[1-4] will likely have a much higher AUW with a matching decrease in flight time and agility.  Determining the Block-1 MFW is a key goal of the initial development efforts.

### Propulsion Subsystem

Propulsion Subsystem design is an iterative process balancing payload lift capability verses flight time.  [xCalc](http://www.ecalc.ch/xcoptercalc.php?ecalc&lang=en) to analyse and optimize the propulsion subsystem.  The initial analysis will only include the weight of the airframe and propulsion subsystems.  This will be enhanced as the Block-1 design progresses.

#### Propellers

The Danaus airframe is a 250 class mini quad-rotor airframe capable of swinging up to a 5" propeller. Generally with other things being equal (i.e. size, pitch, air foil, material) 3 blade propellers generate more thrust with less efficiency than to 2 blade propellers. Two and three blade propellers from three manufactures will be analyzed with [xCalc](http://www.ecalc.ch/xcoptercalc.php?ecalc&lang=en):

Results for [Propeller Analysis Model Setup](Propeller Model Setup) for Hover State:

| Manufacturer | Size | Pitch | Blades | Current(A) | Specific Thrust (g/Watt) | Time (Min) |
| ------------ |:----:|:-----:|:------:| ---------- | ------------------------:| ----------:|
| Gemfan       |   5  |   3   |    2   |       3.97 |                        4 |        9.6 |
| Gemfan       |   5  |   3   |    3   |       3.78 |                      4.2 |       10.1 |
| HQ           |   5  |   3   |    2   |       4.29 |                     3.71 |        8.9 |
| HQ           |   5  |   3   |    3   |       4.09 |                     3.89 |        9.3 |
| GWS          |   5  |   3   |    2   |       3.42 |                     4.64 |       11.2 |
| GWS          |   5  |   3   |    3   |       3.25 |                     4.87 |       11.8 |

[Raw Results for xCalc Propeller Analysis](https://docs.google.com/spreadsheets/d/1gD4S28RZINeoDcvcg_QqSOEAuMKxMaoTsA9MZ7FGaLU/edit?usp=sharing)

The GWS 5x3x3 propeller has the least current draw and highest [Specific Thrust]() leading to the longest flight time at hover.  Also available are a set of Gemfan 5x3x3 Carbon Fiber which may perform better than the GWS 5x3x3.  xCalc does not have the Gemfan CF propellers so performance with need to be tested.

#### Motors

Now to the meat of the problem, selecting a **motor**?  xCalc's Prop-Kv-Wizard with 5x3x3 propeller and projected AUW of 692g recommends the following specifications:

    Kv: 2060 to 2970 rpm/V
    Motor Power of 135 to 230 Watts
    ESC Current Sink: 15 to 25 Amps

Selecting from the xCalc motor database sorted by weight and selecting four motors with highest input power the following will be analyzed:

1. KDEDirect: [KDE1806XF-2350](https://www.kdedirect.com/products/kde1806xf-2350)
3. Lumenier: [RX1806-14](http://www.getfpv.com/lumenier-rx1806-14-2300kv-motor.html)
4. SunnySky: [X1806S-2300](http://www.rcsunnysky.com/html/2014/xsseries_1016/32.html)
5. Xnova: [1806-2300](http://www.espritmodel.com/xnova-multi-rotor-fpv-supersonic-racing-1806-2300-series-brushless-motor-combo.aspx)

| Model        | KDE1806XF-2350 |   RX1806-14 | X1806S-2300 | 1806-2300 | 
| ------------ | --------------:| -----------:| -----------:| ---------:|
| Kv           |           2350 |        2300 |        2300 |      2300 |
| Max Cont. A  |       18A/180s |     13A/60s |     12A/20S |        NA |
| Max Cont. W  |      265W/180s |    165W/60S |     170W/NA |        NA |
| Io A         |       0.4A@10V | 0.58A/12.6V |    0.6A@10V |   0.7A/NA |
| Rm           |      0.117 Ohm |   0.260 Ohm |   0.244 Ohm | 0.120 Ohm |
| Weight*      |            18g |         22g |     20.5g |       21g |
**Unclear which weights include wire and bullet connectors*

Results for [Motor Analysis Model Setup](Motor Model Setup) for Hover State:

| Model          | Current(A) | Power(Watt) | Specific Thrust (g/Watt) | Time (Min) |
| -------------- | ----------:| -----------:| ------------------------:| ----------:|
| KDE1806XF-2350 |      11.08 |       123.0 |                     5.56 |       13.8 |
| RX1806-14      |      13.01 |       144.5 |                     4.87 |       11.8 |
| X1806S-2300    |      12.78 |       141.9 |                     4.91 |       12.0 |
| 1806-2300      |      11.55 |       128.2 |                     5.44 |       13.3 |

[Raw Results for xCalc Motor Analysis](https://docs.google.com/spreadsheets/d/1_zx3IYaeFOZLPAejmVY-HBsBRfYzGMefDbJt7bSFLEE/edit?usp=sharing)

Clearly the KD1806XF-2350 has the best specification and modeled performance. The Xnova is a close second, but there is missing information available on the web.  Unfortunately (*due to brain-dead purchases*) the Lumenier RX1806-14 will be used for the Block-1A build and the use of the KDE1806XF-2350 will be deferred until Block-1B.

#### Battery

For a quick review of current battery technology:

[Battery Technology Review](http://dronesarefun.com/BatteriesForUAV.html)

[![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/battery-comparison-energy-density.jpg)](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/battery-comparison-energy-density.jpg)

The RD-B1 propeller/motor configuration has an estimated (assuming xCalc 65C/100 generic LiPo battery) hover and maximum current consumption:

| Motor/Battery Configuration |         3S1P* |        4S1P* |
| --------------------------- | -------------:| ------------:|
| RX1806-14                   |               |              |
| - Hover                     |        13.10A |       11.84A |
| - Max                       |        36.75A |  Out of Spec |
| KDE1806XF-2350              |               |              |
| - Hover                     |        11.08A |       10.08A |
| - Max                       |        46.93A |        72.6A |
**These number are sensitive to the weight which is a function of the discharge C rate.*

From this, battery packs in the 30C/45C range for 3S1P configuration and 45C/80C for the 4S1P configuration should be optimal.  The reminder of this analysis will focus on the 3SxP configuration deferring the 4SxP until the Block-1B build replacing the RX1806-14 motor with the KDE1806-2350 motor.

Scouring the Internet uncovered the following 3S1P batteries (ok, the some random selection):

* [MaxAMPS 3S 3250mAh 150C](http://www.maxamps.com/proddetail.php?prod=Lipo-3250-111-Pack)
* [Turnigy 3S 3600mAh 20C](http://www.hobbyking.com/hobbyking/store/__9466__Turnigy_3600mAh_3S_20C_Lipo_Pack.html)
* [Zippy Compact 3700mAh 25C](http://www.hobbyking.com/hobbyking/store/__21355__ZIPPY_Compact_3700mAh_3S_25C_Lipo_Pack.html)
* [Lectron Pro 3500mAh 30C/60C](https://www.commonsenserc.com/product_info.php?cPath=37_199&products_id=5888)

Another possibility is to build a [custom battery pack](Custom Battery Pack) from Lithium Ion Cylindrical Cell like [LG 18650 3000mAh 20C](http://www.batteryspace.com/lg-lithium-18650-rechargeable-cell-3-6v-3000mah-10-8wh-20a-rate---lg-18650hg2---iec-un38-3-passed.aspx). Assuming a 10%(by weight) per cell overhead for wiring/shrink tubing/connectors a 3S1P pack would weight 158g with assuming a de-rated discharge capacity 60A.

Two metrics will be used to select a battery system: Energy Desity and xCalc Hover Time. Energy Density is defined as

![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/energy-density.png)

Results for [Battery Analysis Model Setup](Battery Model Setup) for Hover State:

| Brand   | Cells |  mAh | C Rating | Weight |  Energy Density  | Hover Time(min) |
| ------- | -----:| ----:| --------:| ------:|  ---------------:| ---------------:|
| MaxAMPS |     3 | 3250 |      150 |    249 |            39.96 |            12.8 |
| Turnigy |     3 | 3600 |       20 |    299 |            34.45 |            12.4 |
| Zippy   |     3 | 3700 |       25 |    264 |            39.39 |            13.6 |
| Lectron |     3 | 3500 |       30 |    210 |            48.57 |            15.2 |
| LG Chem |     3 | 3000 |       60 |    158 |            60.76 |            14.5 |

[Raw Results for xCalc Battery Analysis](https://docs.google.com/spreadsheets/d/1dLbEUzGq_k_5oIIluu0F5HrBVoGPw9U6fGSfU10N5J4/edit?usp=sharing)

From an Energy Density perspective, The Lectron and the LG Chem batteries are substantially better than the other three.  From a Hover Time perspective the Lectron is better due to the increased capacity, but this advantage would disappear as the parallel cells increases.  Due to the addional equipment needed to build a custom battery pack, an LG Chem 18650 battery pack will be deferred until Block-1C.

#### Electronic Speed Control (ESC)

For commonly available ESC, the primary parameters (this is optimistic, but still looking for information) for the ESC are:

1. Max continuous/burst current (A)
2. Weight (g)
3. Firmware (BLHeli, SimonK, KISS)

From previous [Motor Analysis Model Setup](Motor Model Setup) on a per motor basis:

| Motor/Battery Configuration |         3S1P* |        4S1P* |
| --------------------------- | -------------:| ------------:|
| RX1806-14                   |               |              |
| - Hover                     |         2.94A |        2.62A |
| - Max                       |         8.98A |        13.5A |
| KDE1806XF-2350              |               |              |
| - Hover                     |         2.50A |        2.43A |
| - Max                       |        11.38A |       17.36A |

Indicates a 20A ESC should accommodate both the Block-1A and Block-1B propulsion subsystem. The [Lumenier Mini 20A ESC w/ SimonK AutoShot, 5V/1A BEC (2-4s)](http://www.getfpv.com/electronics/electronic-speed-controllers-esc/lumenier-mini-20a-esc-w-simonk-autoshot-5v-1a-bec-2-4s.html) weighting 8g, with wires and bullet connectors, has been selected.

#### Analysis

Below is a base analysis of the Block-1A configuration. _**Note this does not include the weight and power consumpltion of the Flight Control and other necessary equipment which will be added in later sections**_

[![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/eCalc-Propulsion.png)](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/eCalc-Propulsion.png)

[![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/eCalc-Propulsion-Graph.png)](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/eCalc-Propulsion-Graph.png)

[xCalc Propulsion Model Setup](http://www.ecalc.ch/xcoptercalc.php?ecalc&lang=en&cooling=good&rotornumber=4&config=flat&frame=250&tiltlimit=90&weight=208&calc=sum&elevation=500&airtemp=25&qnh=1013&batteries=0&battcap=3500&battri=0.0052&battv=3.7&battccont=30&battcmax=60&battweight=70.25&chargestate=0&s=3&p=1&battdisc=0.85&esc=0&esccont=20&escmax=30&escri=0.01&escweight=8&motor=lumenier&type=101|rx1806-14**&gear=1&propeller=gws&diameter=5&pitch=3&blades=3&project=RD-B1A)

### Flight Control Subsystem

### Telemetry Subsystem

### Ground Station Subsystem
