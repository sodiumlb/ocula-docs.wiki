# Before you proceed
> This user manual only applies to Rev 1.1 hardware. This hardware is used by firmware developers and a very limited number of testers. If it testing does not identify major issues, this hardware revsion will be the relase candidate.

> Read and understand this User Manual before attempting to install OCULA

## OCULA Device Overview
OCULA is a device replacement for the HCS10017 uncomitted logic array (ULA) IC used in the Tangerine Oric family of 8-bit computers. It aims to be a low production cost, drop-in replacement with some modern conveniences, in the size and shape of the DIP-40 original. OCULA is part of the OCULA/PIVIC twins project that also targets the Commodore VIC-20 family of computers and with the PIVIC replacement device for the MOS 6560/6561 VIC-I.

![Annotated image of the OCULA Rev 1.1 PCB](https://github.com/sodiumlb/ocula-docs/raw/main/docs/images/ocula_device_overview_annotated_1_1.jpg)

### Feature Details
* OCULA-is-the-RAM mode
* TTL RGB analogue video ouput
* Simultanious DVI digital video output (640x480 @ 75Hz)
* Phi system clock generation (no motherboard clock circuit needed)

### Compatibility

#### LOCI
* Current OCULA firmware does not have the exact same MAP timing as the original ULA. RV1 adjustment on LOCI may be needed when changing from ULA to OCULA. An RV1 value for LOCI of 5 has been reported to work well for the first testers.
* Current OCULA firmware does not put the screen data values on the bus that LOCI uses to sniff the display mode. Resuming applications may not work correctly.

### Hardware Revsions

#### Rev 1.0
Initial prototype hardware

##### Rev 1.0 Erratas
* DVI connector solution did not work when mounted in case _Fixed in Rev 1.1_

#### Rev 1.1
Switch to PIVIC style FFC type display connector and lower cost 2MB flash device.

### Hardware Limitiations
* System clock generation doesn't start fast enough for Oric reset (manual reset may be needed)

### Firmware Limitiations
* DVI output is limited to 640x480 at ca 65Hz.
* Only OCULA-is-the-RAM mode has been implemented so far - requiring mux bridges

## OCULA RAM modes explained
The original Oric ULA is responsible for managing and refreshing the Oric system DRAM. It has access to the upper half of the CPU address lines, and controls the muxing of the ULA and CPU addresses into DRAM column and row addresses. It also refreshes the DRAM thrugh its continuous reading of the character and framebuffer memory for generating the video output.

### DRAM-is-the-RAM mode
> DRAM-is-the-RAM mode is not yet implemented

In DRAM-is-the-RAM mode, OCULA behaves as the original ULA and uses the motherboard DRAM as the source for creating the display output. No motherboard modifications are needed.   

### OCULA-is-the-RAM mode
In OCULA-is-the-RAM mode, all system memory is mapped to and served from the internal SRAM of OCULA. No access, refresh etc are routed to the Oric motherboard DRAM. For this mode to work, the ULA address bus _to_ the muxes is switched in OCULA to an input bus _from_ the muxes, and the two 74LS257 muxes IC8 and IC20 on the Oric motherboard are modified with bridged connections that route the lower half of the CPU address bus to the ULA.

The project has design for a small DIP-16 PCB that can be piggybacked on top of, or dropped in for IC8 and IC20 if they are socketed to provide the connection bridges. These mux bridge PCBs bridge (connect directly) each pair of inputs of each mux bit with a resistor. Using resistors instead of shorts protects the CPU and ULA from each other if an original ULA is used or DRAM-is-the-RAM mode is enabled. 

OCULA-is-the-RAM mode has allowed the project to develop faster than otherwise possible, and is the fundation for building future advanced on-device development environments including options like extended RAM, breakpoints and tracing.

## System Reset
The Oric ULA does not have direct access to the system reset line, but is required to provide minimum two periods of the system clock for the Oric 6502 to properly reset. Unfortunately the original Oric reset circuit design is an RC delay type tuned for only a few micro seconds, and that's before aging capacitors and silicon has degraded it. OCULA has got the boot time down to ca 70uS, but this is not good enough for catching the short reset time of the Orics.

Reset issues is a know problem with Oric computers even with standard ULAs. OCULA's clock start delay makes this even more pronounced, and so far the project has not found a way to get the CPU out of a bad state. For new or restauration builds, it is recommended to make the reset longer than the orignial or install a modern reset circuit.

If the Oric does not start properly at power-on due to the reset issue, a manual reset (available on most expansion devices), IRQ or NMI (button on the underside of Oric computers) will get it working.

Other options for securing reliable reset of Oric
* Increase the reset circuit capacitor (C21 on original Oric 1 motherboards) to e.g. 100uF or 150uF
* Use LOCI. Starting with firmware version (future), LOCI has the option to reset Oric on power on


## OCULA Firmware Update
> In-device firmware upgrade has not been implemented yet. Normal "Pico style" upgrade is used untill that eventually has been implemented.

OCULA Firmware is provided as a .UF2 file. No special tools or software are needed to update the OCULA Firmware - connect OCULA to a computer via USB, and drag the .UF2 file to the OCULA USB storage device that appears:
1. Remove OCULA from the Oric OR Leave OCULA in Oric but make sure Oric is powered off
2. Connect the USB-C cable to the host computer first
3. Hold down the OCULA BOOTSEL button (there is only one button)
4. Connect OCULA to the USB-C cable
5. Release the OCULA Firmware button
6. OCULA shows as a USB storage device on the computer. Mount it with your operating system if necessary.
7. On the computer, copy the .UF2 file to the mounted storage device
Wait until the drive becomes disconnected from the computer, or 10 seconds
8. Disconnect the cable, re-install OCULA in the Oric if it was removed in step 1. 

> **Note** User Files cannot be installed through the virtual USB storage device, it is only for Firmware update. 

Project released firmwares can be downloaded from [https://github.com/sodiumlb/ocula-pivic-firmware/releases](https://github.com/sodiumlb/ocula-pivic-firmware/releases)

## Configuration
> In-device configuration has not been implemented yet. 

Configuration changes are made by accessing the OCULA internal monitor program through USB from a host computer. 

### Accessing the monitor program over USB
During normal operation the USB port on OCULA acts as a USB CDC serial device that can be interacted with using an appropriate terminal program.

> ***Note*** Before connecting to USB, read the [section regarding power](https://github.com/sodiumlb/ocula-docs/wiki/OCULA-User-Manual-for-Rev-1.1-Hardware#power)
1. Connect OCULA to a modern host computer with a USB-C cable _without_ pressing the BOOTSEL button.
2. Identify the USB device that has been connected (OS specific)
3. Open your terminal program of choice. E.g. from commandline
* Linux: minicom -D /dev/ttyACM0
* MacOS: screen /dev/cu.usbmodem1
* WebSerial: [WebSerial Terminal program](https://googlechromelabs.github.io/serial-terminal/) (Requires browser with WebSerial support, like Chrome or Edge)
> Device names are examples. Actual device name is identified in step 2. 

### Monitor Commands
The OCULA monitor program has the following working commands.
```
HELP (command)      - This help or expanded help for command or rom.
HELP ABOUT|SYSTEM   - About includes credits. System for general usage.
STATUS              - Show hardware status.
SET (attr) (value)  - Change or show settings.
REBOOT              - Cold start. Load and start selected boot ROM.
0000 (00 00 ...)    - Read or write memory.
````
The SET command allows peristent configuration of OCULA.
```
SET SPLASH (0|1)    - Disable or enable splash screen.
SET SPLASH enables or disables splash screen shown before the computer
clears the screen memory at boot
 0 - disable splash screen
 1 - enable spash screen

SET DVI (0|1|2)     - Query or set display type for DVI output.
SET DVI selects the display type for DVI output.
  0 - 640x480 @ 60Hz <Currently ca 75Hz>
  1 - 720x480 @ 60Hz <Not implemented>
  2 - 720x576 @ 50Hz <Not implemented>

SET MODE (0|1)      - Selects how RAM works in the system
  0 - DRAM-is-the-RAM. Original ULA operation. <Not implemented>
  1 - OCULA-is-the-RAM. Advanced mode. Mux bridges required.
#endif
```

## Installation

Installing OCULA in an Oric requires opening the Oric computer, replacing or modifying parts of the computer with OCULA kit parts. Depending on the individual machine, this may require soldering. What parts of Oric to modify also depends on the feature and estetic style wishes for the installation.

### Mode selection

OCULA can run in two 

| Use case | OCULA Mode | Replace ULA | Mount MUX Bridges | Mount DVI adapter | Note |
|:---------|:-----|:------------|:------------------|:------------------|:-----|
| Pure ULA replacement | DRAM-is-the-RAM | Yes | No | No | ***Mode not supported yet*** |
| ULA replacement + DVI | DRAM-is-the-RAM | Yes | No | Yes | ***Mode not supported yet*** |
| ULA and RAM replacement | OCULA-is-the-RAM | Yes | Yes | No | |
| ULA and RAM replacement + DVI | OCULA-is-the-RAM | Yes | Yes | Yes ||

### Power
The Rev 1.1 hardware can be powered with +5V from both the VCC pin (from the Oric motherboard) and over USB from a host. This is needed for operation when installed in a computer and for updating firmware when OCULA is out of circuit. 
Two diodes ensures power can only flow into OCULA, thus it is not possible to power Oric over USB, nor power USB from the Oric. 
> ***Experts only*** Do not attept this if uncertain. Solder bridge pads SW1 and SW2 on the underside of OCULA bypass the protection diodes. Connecting both bridges creates direct connection between Oric and USB power. 

### ULA Socket
It is highly highly recommended to mount OCULA in a socket and not to solder it to the computer motherboard. The Rev 1.1 hardware is using turned pins to replicate the legs of of the original DIP-40 IC package. This is considered the best widely available option, but it is still a compromise and care should be taken when choosing how to mate OCULA with the Oric.

Turned pins are thicker than normal IC legs and will bend the leaves on single and dual leaf sockets. The socket may no longer work properly or at all with normal legged ICs after having had turned pins inserted. It may work fine with OCULA, but directly mounting OCULA in single or dual leaf sockets is not recommended because of the trouble it may cause later.

* For new builds or restaurations _where permanent use of OCULA is expected_, round hole sockets is the best option.
* For existing leaf based socket systems, or for situations where frequent insertion and removal of OCULA is expected, it is recommeded to use an extra (single or dual) leaf socket as adapter between OCULA and the motherboard socket. This basically gives OCULA thinner legs that are easier to insert/remove and are much more gentle on the motherboard socket.
> The additional socket will also increase the chances of bad connections and the thinner legs are more prone to bending.
> Oric cases have very limited height clearance. Check hights before choosing sockets.
> Known issue - tester kit OCULA pins + socket does not clear case without case spacers

Inserting OCULA in a leaf style socket for the first time has an increased risk of hitting the leaf pin poorly (hitting the pin body instead of the pin gap) and crumpling the pin into the socket, likely ruining the socket pin and possibly the socket. One method to increase the chance of a good insertion is to prepare the socket by inserting a turned pin-row into each rows of the socket. A pin-row can be freely guided to enter the leaf-pin gap instead of hitting the leaf-pin body, and afterwards the pin gap has been widened to reduce the risk of crumpling the pin.
> Tester-kit sockets have been prepared but may still be in danger of damaging the socket


### Mux Bridges
The Oric ULA does not orignally have access to the CPU lower 8 address bits needed for the ULA to act as the RAM or any other feature requiring identifying exact memory address accessed. In the OCULA-is-the-RAM mode OCULA taps into the lower CPU address bits by turning the ULA RAM address lines from outputs to inputs. This then only requires the 74LS257 address muxes IC8 and IC20 to have the inputs to each mux bit to be bridged, connecting the CPU address bits 0..7 to the ULA.

It is possible to do this modification by hand using ca 4.7kOhm resistors to bridge the mux input pin pairs. The resistors should protect the chips from damage in the case an original ULA or an ORIC in DRAM-is-the-RAM mode is used. For convenienece the project has developed a simple passive PCB in the outline of a DIP-16 with bridging resistors, and a 3D-printed piggyback adapter that allows solderless mounting of the bridge PCB on existing mux chips.

> The bridge PCB is not orientation dependent as long as the resistors point down (originally allowing soldering to pads on the rear side of motherboard)

![OCULA Mux bridge piggyback adapter](https://github.com/sodiumlb/ocula-docs/raw/main/docs/images/ocula_mux_piggyback_mounted.jpg)

The piggyback adapter snaps onto a mux chip and presses thin leads agains the mux chip input pins to form the bridge connections. For any friction fit system, this may not always form a solid connection the first time. It is recommended to check that the connections are made properly by using a multimeter in continuity mode and check that each of the 16 bridge points are connected.

> This pin mapping may only correspond to original Oric motherboards. Other implementations may have rearranged mux pairs.

| Mux IC | Pin | Signal | System IC | Pin |
|:-------|:----|:-------|:----------|:----|
| IC8 |  2 | MA1 | ULA | 36 |
| IC8 |  3 |  A1 | CPU | 10 |
| IC8 |  5 | MA0 | ULA | 38 |
| IC8 |  6 |  A0 | CPU |  9 |
| IC8 | 10 |  A5 | CPU | 14 |
| IC8 | 11 | MA5 | ULA |  2 |
| IC8 | 13 |  A4 | CPU | 13 |
| IC8 | 14 | MA4 | ULA |  3 |
| IC20 |  2 | MA3 | ULA |  4 |
| IC20 |  3 |  A3 | CPU | 12 |
| IC20 |  5 | MA2 | ULA | 37 |
| IC20 |  6 |  A2 | CPU | 11 |
| IC20 | 10 |  A6 | CPU | 15 |
| IC20 | 11 | MA6 | ULA | 40 |
| IC20 | 13 |  A7 | CPU | 16 |
| IC20 | 14 | MA7 | ULA | 39 |


For new builds or systems with socketed mux chips, it is possible to use the mux bridge PCBs as replacement for the mux chips by separating it from the piggyback adapter. Note that used in this way only OCULA-is-the-RAM mode is usable and the system DRAM is not accessed.

### DVI
OCULA includes optional digital DVI video output. This requires a 20-pin 0.5mm pitch opposite-side pads FFC cable and a connector adapter to give a standard ditigal video connector to the Oric. The digital video out runs in parallel with the orignial RGB output.

> The FFC cable MUST be installed with the silver cable pads facing DOWN in the sockets at both ends of the cable.

![FFC connecting to PIVIC with cable the wrong way](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/pivic_ffc_connect_bad.jpg)![FFC connecting to PIVIC with cable the right way](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/pivic_ffc_connect_good.jpg)

![FFC connecting to PIVIC with cable the wrong way](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/dvi_ffc_connect_bad.jpg)![FFC connecting to PIVIC with cable the right way](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/dvi_ffc_connect_good.jpg)

The FFC connector is of latch type. Before connecting the cable, flip the black plastic latch carefully to the open position before inserting the cable and closing the latch
> Inserting nails or tools too far into the FFC socket to flip the latch open may bend or break contacts inside the connector. Ask me how I know...

![FFC latch connector](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/pivic_ffc_latch.jpg)

### DVI Oric Case Adapter
A micro-HDMI type DVI connector adapter for Oric 1 and Atmos type cases is being tested. It has been designed to fit in the space of the RF modulator and thus requires removal of the modulator to mount which involves desoldering, and a longer screw used to mount the adapter to the case.

![Micro DVI adapter parts](https://github.com/sodiumlb/ocula-docs/blob/main/docs/images/ocula_micro_dvi_full_exploded.jpg)

![Micro DVI adapter mounted](https://github.com/sodiumlb/ocula-docs/blob/main/docs/images/ocula_micro_dvi_full_mounted.jpg)