### Overview

The Block-1 Ground Station is responsible for:

* Aircraft Configuration
* Flight Telemetry Recording
* Mission Planning
* Mission Analysis
* Manual Flight Operations (MFO)
* Emergency Fail-Safe Operations (EFSO)

### Linux Installation

1. Install [VMware Fusion 8](http://www.vmware.com/products/fusion/)

2. Install [Linux 14.04 LTS](http://releases.ubuntu.com/14.04/ubuntu-14.04.4-desktop-amd64.iso) in VM with the following machine setting
   * 2 Cores
   * 2048MB Ram
   * 768MB Shared Graphics Memory
   * 40GB Hard Disk
   * Bridge Network Autodetect
   * Sound Card
   * Hardware Version 12

3. Update Linux, install open-vm-tools, remove Ubuntu's Modem Manager

   ```
      sudo apt-get update
      sudo apt-get upgrade
      sudo apt-get install open-vm-tools open-vm-tools-desktop
      sudo apt-get --purge remove modemmanager
  ```

4. Add user to dialup group, add local bin and icon directories and reboot

   ```
      mkdir ~/bin ~/.icons
      sudo usermod -a -G $USER dialout 
      sudo reboot
   ```

5. Install [OpenTx Companion 2.1.8](http://downloads-21.open-tx.org/companion/companion21_2.1.8_amd64.deb)

   ```
      wget -P ~/Downloads http://downloads-21.open-tx.org/companion/companion21_2.1.8_amd64.deb
      sudo dpkg -i ~/Downloads/companion21_2.1.8_amd64.deb
      sudo apt-get -f install
      cp /usr/share/applications/companion21.desktop ~/Desktop
      chmod ug+x ~/Desktop/companion21.desktop
   ```

6. Install [APM Planner 2.0.20](http://firmware.ardupilot.org/Tools/APMPlanner/apm_planner_2.0.20_ubuntu_trusty64.deb)

   ```
      wget -P ~/Downloads http://firmware.ardupilot.org/Tools/APMPlanner/apm_planner_2.0.20_ubuntu_trusty64.deb
      sudo dpkg -i ~/Downloads/apm_planner_2.0.20_ubuntu_trusty64.deb
      sudo apt-get -f install
      cp /usr/share/applications/apmplanner2.desktop ~/Desktop
      chmod ug+x ~/Desktop/apmplanner2.desktop
  ```

7. Install [QGroundControl 2.9.7b AppImage](https://github.com/mavlink/qgroundcontrol/releases/download/v2.9.7b/qgroundcontrol.AppImage)

   ```
      wget -P ~/bin https://github.com/mavlink/qgroundcontrol/releases/download/v2.9.7b/qgroundcontrol.AppImage
      wget -P ~/Desktop https://raw.githubusercontent.com/rocket-drone/flight-stack/master/project/qgroundcontrol.desktop
      wget -P ~/.icons https://media.githubusercontent.com/media/rocket-drone/flight-stack/master/project/qgroundcontrol.png 
      chmod ug+x ~/bin/QGroundControl.AppImage ~/Desktop/qgroundcontrol.desktop
   ```