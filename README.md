# PCB Design Projects

PCB design and embedded hardware projects made in **KiCad** by **Jaza Saifi**, Diploma in Electronics & Communication Engineering from Jamia Millia Islamia, New Delhi (completed May 2026).

📧 write2jazaa@gmail.com

---

## Projects

| Project | Description | Folder |
|---|---|---|
| RTC Module | DS1307 real-time clock board with EEPROM and temperature sensor | [RTC-Module](./RTC-Module) |
| IR Sensor Module | IR sensor schematic and PCB layout | [IR-Sensor-Module](./IR-Sensor-Module) |
| USB-to-UART Converter | USB-to-UART converter schematic and PCB layout | [USB-to-UART](./USB-to-UART) |
| 74HC595 Symbol & Footprint | Custom KiCad symbol and footprint for the 74HC595 shift register | [74HC595-Symbol-Footprint](./74HC595-Symbol-Footprint) |

---

## 1. RTC Module (DS1307)

A real-time clock module with battery backup, an EEPROM and a temperature sensor, connected through a 5-pin header.

**Main components**
- DS1307Z+ real-time clock (SOIC-8)
- Crystal (HC-52 footprint)
- CR2032 coin-cell holder (Keystone 1058)
- AT24CS01-SSHM EEPROM (SOIC-8)
- DS18B20Z temperature sensor (SOIC-8)
- Status LED and 0402 resistors
- 5-pin header: +5V, Temp_Sensor, RTC_SDA, RTC_SCL, GND

**Board details**
- 2-layer PCB, about 42 x 25 mm, 1.6 mm thickness
- Panelized version with 6 boards (2 x 3 panel)

**Files**
- `RTC_Design.kicad_sch` – schematic
- `RTC_Design.kicad_pcb` – PCB layout
- `panelized.kicad_pcb` – panelized board

**Schematic**

![RTC schematic](./RTC-Module/images/RTC_Schematic_Design.png)

**PCB layout**

![RTC PCB layout](./RTC-Module/images/RTC_Design.png)

**3D views**

| View 1 | View 2 | View 3 |
|---|---|---|
| ![RTC 3D view 1](./RTC-Module/images/RTC_3D_View_1.png) | ![RTC 3D view 2](./RTC-Module/images/RTC_3D_View_2.png) | ![RTC 3D view 3](./RTC-Module/images/RTC_3D_View_3.png) |

**Panelized board (6 boards)**

![RTC panelized](./RTC-Module/images/panelized.png)

---

## 2. IR Sensor Module

An IR sensor module that compares the signal from an IR photodiode against an adjustable threshold and drives an output and an indicator LED.

**Main components**
- IR204A infrared LED (D2) and photodiode (D1)
- LM358 op-amp used as a comparator (U1A)
- Potentiometer RV1 to adjust the detection threshold
- Indicator LED (D3) and resistors R1, R2, R3
- 3-pin header: +5V, GND, O/P (output)

**What I did**
- Designed the complete IR sensor schematic and PCB layout
- Component placement and PCB routing on a 2-layer board
- Reviewed the 3D PCB model to verify component placement and board layout

**Schematic**

![IR schematic](./IR-Sensor-Module/images/IR_Schematic_Design.png)

**PCB layout**

![IR PCB layout](./IR-Sensor-Module/images/IR_Design.png)

**3D views**

| View 1 | View 2 | View 3 |
|---|---|---|
| ![IR 3D view 1](./IR-Sensor-Module/images/IR_3D_View_1.png) | ![IR 3D view 2](./IR-Sensor-Module/images/IR_3D_View_2.png) | ![IR 3D view 3](./IR-Sensor-Module/images/IR_3D_View_3.png) |

---

## 3. USB-to-UART Converter

- Designed the USB-to-UART converter schematic and PCB layout
- Component placement and PCB routing
- Reviewed the 3D PCB model for physical layout and component positioning


---

## 4. 74HC595 Custom Symbol and Footprint

- Created a custom 74HC595 shift-register symbol in the KiCad Symbol Editor
- Designed and assigned a custom PCB footprint
- Verified pin mapping and component dimensions for PCB integration


---

## How to open the projects

1. Install [KiCad](https://www.kicad.org/download/) (version 8 or later recommended).
2. Download or clone this repository.
3. Open the `.kicad_pro` file inside any project folder.
4. For the 74HC595 project, keep the custom library files in the same folder so the symbol and footprint load correctly.

## Tools used

KiCad (Schematic Editor, PCB Editor, Symbol Editor, Footprint Editor, 3D Viewer)

## About me

I completed my Diploma in Electronics & Communication Engineering (Aug 2023 – May 2026) at Jamia Millia Islamia, New Delhi. I am looking for an entry-level internship or technician role in PCB design, embedded systems or electronics hardware. I also work with C and Arduino.
