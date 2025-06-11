# Before you proceed
> This user manual only applies to Rev 1.0 prototype hardware. This hardware is only used by firmware developers and a very limited number of testers. 

> The Rev 1.0 prototype hardware has erratas and limitations that require particular care by the user to avoid damage to equipment.

> Read and understand this User Manual before attempting to install OCULA

## OCULA Device Overview
OCULA is a device replacement for the HCS10017 uncomitted logic array (ULA) IC used in the Tangerine Oric family of 8-bit computers. It aims to be a low production cost, drop-in replacement with some modern conveniences, in the size and shape of the DIP-40 original. OCULA is part of the OCULA/PIVIC twins project that also targets the Commodore VIC-20 family of computers and with the PIVIC replacement device for the MOS 6560/6561 VIC-I.

![Annotated image of the OCULA Rev 1.0 PCB](https://github.com/sodiumlb/ocula-docs/raw/main/docs/images/ocula_device_overview_annotated.jpg)

### Feature Details
* OCULA-is-the-RAM mode
* TTL RGB analogue video ouput
* Simultanious DVI digital video output (640x480 @ 75Hz)
* Phi system clock generation (no motherboard clock circuit needed)

### Compatibility

### Rev 1.0 Erratas

### Hardware Limitiations
* System clock generation doesn't start fast enough for Oric reset (manual reset may be needed)

### Firmware Limitiations
* DVI output is limited to 640x480 at ca 75Hz.
* Only OCULA-is-the-RAM mode has been implemented

## OCULA RAM modes explained
The original Oric ULA is responsible for managing and refreshing the Oric system DRAM. It has access to the upper half of the CPU address lines, and controls the muxing of the ULA and CPU addresses into DRAM column and row addresses. It also refreshes the DRAM thrugh its continuous reading of the character and framebuffer memory for generating the video output.

### DRAM-is-the-RAM mode
> DRAM-is-the-RAM mode is not yet implemented

In DRAM-is-the-RAM mode, OCULA behaves as the original ULA and uses the motherboard DRAM as the source for creating the display output. No motherboard modifications are needed.   

### OCULA-is-the-RAM mode
In OCULA-is-the-RAM mode, all system memory is mapped to and served from the internal SRAM of OCULA. No access, refresh etc are routed to the Oric motherboard DRAM. For this mode to work, the ULA address bus _to_ the muxes is switched in OCULA to an input bus _from_ the muxes, and the two 74LS257 muxes IC8 and IC20 on the Oric motherboard are replaced with bridged connections that route the lower half of the CPU address bus to the ULA.

The project has design for a small DIP-16 PCB that can be dropped in for IC8 and IC20 if they are socketed to provide the connection bridges.

OCULA-is-the-RAM mode has allowed the project to develop faster than otherwise possible, and is the fundation for building advanced on-device development environments including options like extended RAM, breakpoints and tracing. 

## System Reset
The Oric ULA does not have direct access to the system reset line, but is required to provide minimum two periods of the system clock for the Oric 6502 to properly reset. Unfortunately the original Oric reset circuit design is an RC delay type tuned for only a few micro seconds, and that's before aging capacitors and silicon has degraded it. OCULA has got the boot time down to ca 70uS, but this is not good enough for catching the short reset time of the Orics.

Reset issues is a know problem with Oric computers even with standard ULAs. OCULA's clock start delay makes this even more pronounced, and so far the project has not found a way to get the CPU out of a bad state. For new or restauration builds, it is recommended to make the reset longer than the orignial or install a modern reset circuit.

If the Oric does not start properly at power-on due to the reset issue, a manual reset (available on most expansion devices), IRQ or NMI (button on the underside of Oric computers) will get it working. 

## OCULA Firmware Update
> In-device firmware upgrade has not been implemented yet. Normal "Pico style" upgrade is used untill that eventually has been implemented.

OCULA Firmware is provided as a .UF2 file. No special tools or software are needed to update the PIVIC Firmware - connect OCULA to a computer via USB, and drag the .UF2 file to the OCULA USB storage device that appears:
1. Remove OCULA from the Oric
2. Connect the USB-C cable to the host computer first
3. Hold down the OCULA BOOTSEL button (there is only one button)
4. Connect OCULA to the USB-C cable
5. Release the OCULA Firmware button
6. OCULA shows as a USB storage device on the computer. Mount it with your operating system if necessary.
7. On the computer, copy the .UF2 file to the mounted storage device
Wait until the drive becomes disconnected from the computer, or 10 seconds
8. Disconnect the cable, re-install OCULA in the Oric

> **Note** User Files cannot be installed through the virtual USB storage device, it is only for Firmware update. 

Project released firmwares can be downloaded from [https://github.com/sodiumlb/ocula-pivic-firmware/releases](https://github.com/sodiumlb/ocula-pivic-firmware/releases)
> Firmware project may not be public yet

## Configuration
> In-device configuration has not been implemented yet. 

Configuration changes are made by accessing the OCULA internal monitor program through USB from a host computer. 

### Accessing the monitor program over USB
During normal operation the USB port on OCULA acts as a USB CDC serial device that can be interacted with using an appropriate terminal program.

> ***Note*** Before connecting to USB, read the [section regarding power](https://github.com/sodiumlb/ocula-docs/wiki/OCULA-User-Manual-for-Rev-1.0-Prototype-Hardware#power)
Due to the power challenge on Rev 1.0 hardware, it is recommended to power on the Oric before connecting USB, and disconnecting USB before powering off the Oric.
1. Connect OCULA to a modern host computer with a USB-C cable _without_ pressing the BOOTSEL button.
2. Identify the USB device that has been connected (OS specific)
3. Open your terminal program of choice. E.g. from commandline
* Linux: minicom -D /dev/ttyACM0
* MacOS: screen /dev/cu.usbmodem1
* WebSerial: [WebSerial Terminal program](https://googlechromelabs.github.io/serial-terminal/) (Requires browser with WebSerial support, like Chrome or Edge)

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
The SET command allows peristent configuration of PIVIC.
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
```

## Installation

### Power
The Rev 1.0 hardware can be powered from both the VCC pin and over USB from a host. This is needed for operation when installed in a computer and for updating firmware when OCULA is out of circuit. 
Powering over USB when installed is not recommended and could be dangerous.
Rev 1.0 hardware has a diode to make sure power does not flow from VCC to USB, but it will flow from USB to VCC. This basically powers over USB the computer the OCULA is installed in, which may be a problem depending on how the Oric is else connected. In particular, the creative 5V regulation circuit of the original Orics may create a damaging voltages over common ground connections.

### ULA Socket
It is highly highly recommended to mount OCULA in a socket and not to solder it to the computer motherboard. The Rev 1.0 hardware is using turned pins to replicate the legs of of the original DIP-40 IC package. This is considered the best widely available option, but it is still a compromise and care should be taken when choosing how to mate OCULA with the Oric.

Turned pins are thicker than normal IC legs and will bend the leaves on single and dual leaf sockets. They may no longer work properly or at all with normal legged ICs. It may work fine with PIVIC, but directly mounting OCULA in single or dual leaf sockets is not recommended because of the trouble it may cause later.

* For new builds or restaurations where permanent use of OCULA is expected, round hole sockets is the best option.
* For existing leaf based socket systems, or for situations where frequent insertion and removal of OCULA is expected, it is recommeded to use an extra (single or dual) leaf socket as adapter between OCULA and the motherboard socket. This basically gives OCULA thinner legs that are easier to insert/remove and are much more gentle on the motherboard socket.
> The additional socket will also increase the chances of bad connections and the thinner legs are more prone to bending.
> Oric cases have very limited height clearance. Check hights before choosing sockets.

### DVI
> Rev 1.0 hardware has a design weakness where micro-HDMI type DVI connector on the OCULA PCB is placed such that any typical display cable will interfere with the keyboard and the cassette port connectors on original Oric motherboards.

This means the Rev 1.0 hardware can only really be used with the DVI cable connected to external display in two different ways:
1. In an unmodified Oric motherboard by stacking enough sockets that the DVI cable clears the keyboard and cassette port connectors. It is not possible to close the case in this setup.
2. In a modified (or newly built) Oric mother board where the cassette port is not populated and the keyboard header pins are trimmed. The stiff display connector can then exit the case through the opening left by the missing cassette port. 

The plan is to switch OCULA to PIVIC style FFC connector for DVI output, and design a case adapter that can replace the RF modulator for those who want DVI output without modifying the case.

### DVI Oric Case Adapter
Planned. The idea for exposing the DVI connection without modifications to the case is to create a mini- or micro-HDMI type connector board for the DVI signal as a replacement for the RF modulator output.  

