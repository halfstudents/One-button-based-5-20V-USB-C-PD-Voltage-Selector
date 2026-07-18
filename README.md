# One-button-based-5-20V-USB-C-PD-Voltage-Selector
[USB-C PD Selects the Voltage from 5V to 20V at the Press of a Button with CH224K + CH32V003 RISC-V](https://www.instructables.com/One-Button-Based-5-20V-USB-C-PD-Voltage-Selector)

In the past, I have worked on Power Delivering (PD) ICs. They are perfect for getting instant voltage from a GaN charger. I made a simple, standalone board that lets me select different PD voltages by charging the register settings. But why not keep it more usable with a single-button setup and a 10-cent microcontroller? No OLED displays, no rotary encoders, no over-engineering, just a simple toggle button with a few LEDs. That is exactly what I built in this project using the CH224K USB PD sink controller and the CH32V003F4P6, both made on WCH hardware.

<img width="1028" height="768" alt="Image" src="https://github.com/user-attachments/assets/558d172c-adc6-44ef-9fcc-b79432cccd83" />

The idea is straightforward. You plug in a USB-C PD charger, press the button to cycle through 5V, 9V, 12V, 15V, and 20V, and the corresponding LED lights up to tell you which voltage is currently active. I have designed the circuit in EasyEDA and manufactured the PCB with [JLCPCB](https://jlcpcb.com/?from=audrey3) to realize this idea. In this session, I will share the code and hardware files so you can easily build your own. Let’s get started.

**What Is USB Power Delivery?**

Traditional USB ports give you 5V, and that is it. USB PD is a protocol that allows a charger and a device to negotiate higher voltages and currents over the USB-C cable. A typical USB PD charger can deliver 5V, 9V, 12V, 15V, and 20V, with a maximum power of 100W. This came into play when fast charging became popular in mobile phones: it is easy to charge at a higher voltage while fast charging because the mobile's internal circuits buck down and charge the battery at a higher current locally.

This negotiation happens over the CC (Configuration Channel) lines on the USB-C connector. The sink device tells the source what voltage it wants, and the source either agrees or offers the closest available option. This makes PD sink boards incredibly useful for makers and electronics hobbyists. Here, I have a dedicated chip for all this: CH224K. Based on three configuration pins (CFG1, CFG2, CFG3), it automatically negotiates the voltage with the PD source. You can use fixed resistor values, or you can drive the CFG pins with a microcontroller for dynamic voltage selection, which is exactly what I am doing here.

**Choosing a microcontroller for action**

The main problem is the device's cost; I cannot pick a controller that exceeds the device's cost beyond the actual functionality cost. CH32V003F4P6 is WCH's ultra-low-cost $0.10 MCU. Despite the price, it is surprisingly capable for simple control tasks like this project.

For this project, I am using 9 GPIO pins total. 3 for driving the CH224K configuration pins, 5 for the indicator LEDs, and 1 for reading the push button.

**Components Required**

USB Type‑C Connector

CH224K

CH32V003F4P6

LM317DCYR

LEDs

1 kΩ Resistors

10 kΩ Resistors

Voltage Divider Resistors

100 nF Capacitors

1 µF Capacitors

16 pF Capacitor

Push Button Switch

Screw Terminal Block

Custom PCB from [JLCPCB](https://jlcpcb.com/?from=audrey3)

**Circuit Diagram**

The USB Type-C connector is a standard 16-pin one. The VBUS pins carry the PD voltage from the charger, and the CC1/CC2 lines connect directly to the CH224K for PD communication. The three configuration pins CFG1, CFG2, and CFG3 are connected to the MCU's PD2, PD3, and PD4 pins, respectively. 

<img width="1129" height="539" alt="Image" src="https://github.com/user-attachments/assets/fa6fb5e1-61eb-45a9-8bc4-15c49d5d0697" />

There is a 10K pull-down resistor on the VDD line and decoupling capacitors to provide clean power to the IC. The PG (Power Good) pin of the CH224K directly drives LED2 through a 1K resistor. This LED lights up at the corresponding voltage at the output. I chose the LM317 because it can handle a wide input voltage range, which is important here since the VDD rail voltage varies with the selected PD voltage. Whether you have 5V or 20V on the input, the LM317 keeps the MCU supply at a stable 3.3V. 

Note: Solder the MCU after configuring the LM317 potentiometer to 3.3V; otherwise, you will burn the MCU. 

The firmware uses this exact table to set the correct voltage on each button press:

CFG1,2,3 and Voltage

1    -   -    5V

0  0  0  9V

0  0  1  12V

0  1  1  15V

0  1  0  20V

**PCB Design**

I designed the PCB in EasyEDA as a compact two-layer board. The layout is organized with the USB-C connector on the left, the CH224K and supporting components in the center, and the indicator LEDs, button, and output terminal on the right. The board has silkscreen labels for the voltage levels 5, 9, 12, 15, 20 next to each indicator LED. 

<img width="2010" height="623" alt="Image" src="https://github.com/user-attachments/assets/d17d4be5-9bbc-4521-8c68-c67cde72e2d7" />

The Power Good LED and the "PD ON" label are placed near the CH224K section. For the power traces carrying VBUS current, I used wider traces to handle the higher currents that USB PD can deliver (up to 5A at 20V, that is 100W). The LM317 regulator is positioned centrally with adequate copper area for heat dissipation. I get 5 of them fabricated from JLCPCB because they offer the best price-to-performance. I never had a problem fabricating the PCBs from JLC. Get your fabrication files(Gerber/BOM/CPL) from here and get started. 

**Power Good LED**

One detail I really like about this design is the Power Good LED (LED2). This LED is not controlled by the microcontroller at all. It is directly connected to the CH224K's PG (Power Good) output pin via a 1K resistor (R11).

When the CH224K successfully negotiates the requested voltage with the PD, the PG pin goes HIGH, and LED2 lights up. If the negotiation fails, the PG pin stays LOW, and LED2 remains off. This gives you an independent, hardware-level confirmation that the output voltage is correct and stable. This is especially useful during development and debugging. If your voltage indicator LED shows 20V but the Power Good LED is off, you immediately know the charger could not deliver the requested voltage.

**Testing and Working:**

After assembling one of them, I turned it ON! Using a USB meter in series with the charger. This will help to monitor the current and provide overcurrent protection. So if anything goes wrong, the circuit will automatically power down. 

<img width="768" height="576" alt="Image" src="https://github.com/user-attachments/assets/5f9a6e2b-da45-4c0b-bff8-5f93153f264c" />

After clearly getting it worked and measuring the idle current, I switched to the charger directly.

Then connected a multimeter in voltage mode, and here are the results. You can see the full build in this video.

**Outro**

<img width="1024" height="768" alt="Image" src="https://github.com/user-attachments/assets/0a9b8d9f-4326-4d5f-b835-78a6bba33c51" />

This USB PD Voltage Selector project combines two excellent WCH chips. With a single button press, you can cycle through 5V, 9V, 12V, 15V, and 20V, with clear LED indication of the selected voltage and hardware-driven Power Good confirmation. The total cost of this board is remarkably low, thanks to the CH224K and CH32V003 being among the most affordable chips in their respective categories. The firmware is simple, open-source, and easy to modify if you want to add features like EEPROM-based last-mode memory or a long-press to jump directly to a specific voltage. The hardware is minimal, and all the components are easy to source. This project helps you build your own USB PD voltage selector. If you have any questions, suggestions, or ideas for improvements, please comment below. Happy building!
