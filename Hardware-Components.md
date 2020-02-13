# Introduction <img align="right" width="100" height="100" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/Logos/RubusThicket.bmp">  

Here is the list of all components needed to construct the Mini HPCC 'RubusThicket'

## Contents 
* [Raspberry-Pi-3B+](#raspberry-pi-3b+)
* [Raspberry-Pi-POE-Hat](#raspberry-pi-poe-hat)
* [DLink-DGS-1000-08P](#dlink-dgs-1000-08P)
* [7Inch-Display-Screen](#7inch-display-screen)
* [External-Fans](#external-fans)

## Raspberry-Pi-3B+ 
<img align="right" width="500" height="350" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/ComponentImages/RPI3BPlus.jpeg"> 

* Broadcom BCM2837B0, Cortex-A53 (ARMv8) 64-bit SoC @ 1.4GHz 
* 1GB LPDDR2 SDRAM
* 2.4GHz and 5GHz IEEE 802.11.b/g/n/ac wireless LAN, Bluetooth 4.2, BLE
* Gigabit Ethernet over USB 2.0 (maximum throughput 300 Mbps)
* Extended 40-pin GPIO header
* Full-size HDMI
* 4 USB 2.0 ports
* CSI camera port for connecting a Raspberry Pi camera
* DSI display port for connecting a Raspberry Pi touchscreen display
* 4-pole stereo output and composite video port
* Micro SD port for loading your operating system and storing data
* 5V/2.5A DC power input
* Power-over-Ethernet (PoE) support (requires separate PoE HAT)
 

## Raspberry-Pi-POE-Hat
<img align="right" width="473" height="453" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/ComponentImages/POEHat.PNG">

* Support 802.3af PoE network standard
* Fully isolated switch mode power supply (SMPS)
* 4.37-57 V DC, Class 2 device; 5V/2.5A DC output
* 5.25mm x 25mm brushless cooling fan delivering 
* 25mm x 25mm brushless fan for processor cooling
* Fan control

>The PoE HAT works by converting the incoming 48V from the Ethernet lines to 5V using a flyback transformer. In simple terms, the primary side of the transformer is switched across the 48V, and energy is stored in the transformer in the form of a magnetic field. The primary is then disconnected and the magnetic field collapses. This changing magnetic field induces a voltage (scaled based on the transformer turns ratio) in the secondary, which is rectified by a [Schottky diode](https://en.wikipedia.org/wiki/Schottky_diode) and output capacitance. This output capacitance is formed from the output capacitors on the PoE HAT itself, the capacitors on the Raspberry Pi 5V rail, and, when the switch is on, the VBUS reservoir capacitors.

## DLink-DGS-1000-08P

<img align="right" width="350" height="325" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/ComponentImages/DGS-1100-08P.png">

* 8 x 10/100/1000BASE-T PoE ports
* Supports IEEE 802.3at PoE
* Compact design for convenient placement
* Fanless design for silent operation
* Innovative D-Link Green energy-saving features 
* Complete web interface for comprehensive switch management
* 77.9 W (PoE on), 4.6 W (PoE off)

This will be used to provide PoE for the 'RubusThicket' 


## 7Inch-Display-Screen
<img align="right" width="442" height="329" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/ComponentImages/7inchScreen.PNG">

* Screen Resolution: 1024 x 600 pixels hardware resolution, configurable by software up to 1920×1080
* 5 finger capacitive touch input (USB ID 16B4:0705)
* Power consumption : 800mA/5Volt
* Power on/off tact switch
* 3.5mm audio jack and differential L/R speaker port to support HDMI audio output (only 48Khz sampling rate is available)
* OSD menu supports with buttons for power management, brightness/contrast/volume adjustment, etc.
* Wide Viewing angle (in degree) : Left 75, Right 75, Up 75, Down 75
* Screen Dimensions : 172.9 x 124.3 x 15 mm including buttons and connectors
* Viewable screen size : 153.6 x 86.64 mm (active area)

## External-Fans
<img align="right" width="442" height="329" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/ComponentImages/fan.png">

* Dimension: 40*40*10mm
* Housing: Black PBT (UL94V-0)
* Fan Blade: 7 Blades, Black PBT (UL94V-0)
* Bearing System: Two Ball Bearings
* Rated Voltage: 5V DC
* Operating Voltage Range: 4.5-5.5V DC
* Start-up Voltage: 3.5V DC
* Rated Current: 0.08A (0.20A Max.)
* Rated Power: 0.40W (1.0W Max.)
* Rated Speed: 6000PRM
* Air Flow: 7.32CFM
* Air Pressure: 2.98mmH2O
* *Noise Level: 26.26dB(A)
* Conform to RoHS: Yes
* Life Expectancy: 50000H at 25degree test
* Net Weight: 18.7g
