# Overview
WISP6 is a hardware platform intended for hardware/firmware development and demos.
Corresponding firmware is found here: https://github.com/wisp/wisp6-firmware

Use LED_Demo and simpleAckDemo to confirm that hardware is functioning.

# Getting started
1. Receive and inspect hardware
2. Flash MSP430 firmware

## Flashing MSP430
Install Code Composer Studio (CCS) from Ti's website: https://www.ti.com/tool/CCSTUDIO
Use the MSP-FET for flashing: https://www.ti.com/tool/MSP-FET
Install drivers for the MSP-FET from the Ti site

The WISP6 uses a [50 mil pitch header from Mill-Max](https://www.digikey.com/en/products/detail/mill-max-manufacturing-corp/851-43-004-20-001000/2264639). You'll need a custom adapter from the 20-pin JTAG to 4-pin SWD configuration to fit the WISP6.

Be sure that the 4-pin SWD debug header is inserted in the correct orientation. GND corresponds to the square pin on the WISP6 debug header. Check the PCB design if needed.
The MSP-FET provides 3.3V power to the WISP6 by default. The voltage level is configurable within CCS.

Once you have flashing tools ready, open CCS and navigate to the project you want to flash (LED_Demo recommended to start) and find the Flash Project option.
<img width="664" height="531" alt="image" src="https://github.com/user-attachments/assets/7359b933-6e08-4093-95a7-950701668dc2" />

# Using WISP6 with wireless energy harvesting
The WISP6 has RF energy harvesting firmware that gathers energy from the unlicensed 915 MHz ISM band.
The power output of the harvester is not connected to the WISP6 system by default. This allows you to inject or measure power externally.

To connect the RF harvester, place a jumper across the bottom 2 pins of P4 on the WISP6
<img width="1352" height="1014" alt="IMG_7421" src="https://github.com/user-attachments/assets/a6de737a-a6d5-4e59-a739-66288fffbac7" />

With this connected, the WISP will boot up and execute firmware when in the presence of a strong enough 915 MHz ISM band RF energy source. The WISP may need some time to initially charge it's storage capacitors before you see a first response. For LED_Demo, you'll see periodic flashing. 

# Using simpleAckDemo with an RFID reader
simpleAckDemo firmware can be used to respond to an RFID reader.

Testing for the 2026 WISP6V2.1 run was done using a speedway RFID reader and Impinj's itemtest software:
1. Install ItemTest software from Impinj for Windows: https://support.impinj.com/article/208589707
2. Connect Speedway RFID reader to power, then your computer using Ethernet. Recommended to do this through an Ethernet switch.
3. Connect antenna to Speedway RFID reader port
4. Open ItemTest software and add reader using "Data Sources" tab. You'll need to find the Speedway reader's IP address for this.
5. Configure antennas in the reader to use the antenna port(s) that your antennas are connected to. The other parameters can be left default. Save configuration.
6. Navigate to the inventory menu and press the play/pause button to start reading tags

The RFID reader will broadcast 915 MHz energy and any active WISP6's in the area should respond and show up in the reader menu. Since WISP6's have hardcoded parameters by default, they will usually all have the same ID number.
simpleAckDemo can be run with wireless energy harvesting or when powered from a debugger.

Octane SDK can be used for direct programmatic control of the RFID reader: https://support.impinj.com/article/202755268