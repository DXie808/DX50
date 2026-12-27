50% Mechanical Keyboard PCB
======================================
### Project Overview:
* Designed a custom PCB for a 50% mechanical keyboard using KiCad, featuring an ATmega32U4-based microcontroller architecture and a row-column switch matrix.
* The project involved hardware prototyping, schematic design, PCB layout and routing, component integration, soldering, and embedded firmware development using QMK.

### Features:
* Custom 50% mechanical keyboard PCB designed in KiCad.
* Row-column switch matrix architecture.
* ATmega32U4-based microcontroller using an Arduino Pro Micro.
* Through-hole component assembly and soldering.
* Custom QMK firmware configuration.
* Low-level AVR GPIO configuration.

### Hardware prototyping:
* Initially assembled and soldered a 3×3 keyboard prototype using through-hole components and breakout boards. 
* Wired the row-column switch matrix to an Arduino Pro Micro and developed firmware to enable full keyboard functionality.

### PCB Design:
* Developed the electrical schematic for the keyboard's row-column matrix and microcontroller connections.
* Sourced MX mechanical switch and 1N4148 diode footprints from Joe Scotto's open-source KiCad library.
* Arranged component footprints to accommodate the physical keyboard layout and electrical connections.
* Routed electrical connections between switches, diodes, and microcontroller I/O pins.
* Organized the keyboard matrix to accommodate the ATmega32U4's available I/O pins.

### Firmware Development:
* Developed keyboard firmware using QMK's AVR platform for the ATmega32U4 microcontroller.
* Configured port-level GPIO functionality to interface with the keyboard matrix.
* Implemented row-column matrix scanning for key detection.
* Configured firmware to register keyboard inputs and provide full keyboard functionality.

### Project Gallery:
* Initial 3x3 Prototype:
![Prototype](https://github.com/DXie808/DX50/blob/main/Images/3x3%20Prototype.jpg)
* Schematic:
![Schematic](https://github.com/DXie808/DX50/blob/main/Images/Schematic.png)
* PCB Footprint:
![PCB Footprint](https://github.com/DXie808/DX50/blob/main/Images/PCB.png)
* PCB 3D Model:
![PCB 3D Model](https://github.com/DXie808/DX50/blob/main/Images/PCB%203D%20Model.png)
* Final Product:
![Final Product](https://raw.githubusercontent.com/DXie808/DX50/main/Images/Physical%20Product.jpg)

### Credits and References:
* MX Mechanical Switch Footprints: Sourced from Joe Scotto's [ScottoKiCad Library](https://github.com/joe-scotto/scottokeebs/tree/main/Extras/ScottoKicad).
* 1N4148 Diode Footprints: Sourced from the same ScottoKiCad library.
* Reference Tutorial: [How to Design Mechanical Keyboard PCBs with KiCad – Joe Scotto](https://www.youtube.com/watch?v=8WXpGTIbxlQ).
