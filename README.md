# 5V to 3.3V Voltage Regulator (AMS1117-3.3)

This is a small PCB which convert 5V into 3.3V. I used AMS1117-3.3 LDO regulator for it. You can power ESP32, ESP8266, STM32, Raspberry Pi Pico, sensors, OLED display and many other 3.3V things with this.

I made this because I wanted my own small power module which I can use again and again, instead of buying ready made one. Its easy to make, so if you are beginner you can also try it.

---

# Features

- Convert 5V to 3.3V
- Uses AMS1117-3.3 LDO
- Stable 3.3V output
- Small size
- Easy to solder
- Very less components
- Can give upto 1A (but need proper cooling)
- Ready for EasyEDA and JLCPCB



# How it works

AMS1117-3.3 is a LDO (Low Dropout) regulator.

You give 5V to VIN pin and it gives you stable 3.3V on output. The capacitors at input and output side are there to reduce ripple and keep the output stable.

Thats it, nothing much complicated. Its good for giving power to 3.3V microcontrollers and modules.

---

# Pin Description

| Pin | Name | Description |
|------|------|-------------|
| 1 | GND | Ground |
| 2 | VOUT | 3.3V output |
| 3 | VIN | 5V input |
| 4 (Tab) | VOUT | Connected with output inside |

---

# Bill of Materials (BOM) & Manufacturing Cost

| Designator | Component | LCSC Part Number | Purchase Link | Qty | Unit Cost (USD) | Total Cost (USD) |
|------------|-----------|------------------|---------------|----:|----------------:|-----------------:|
| U1 | AMS1117-3.3 Voltage Regulator | *Your LCSC Part No.* | https://www.lcsc.com/search?q=AMS1117-3.3 | 1 | - | - |
| C1 | 10µF Capacitor | *Your LCSC Part No.* | https://www.lcsc.com/search?q=10uF%20Capacitor | 1 | - | - |
| C2 | 10µF Capacitor | *Your LCSC Part No.* | https://www.lcsc.com/search?q=10uF%20Capacitor | 1 | - | - |
| J1 | 2-Pin 2.54mm Header (Input) | *Your LCSC Part No.* | https://www.lcsc.com/search?q=2.54mm%20Header | 1 | - | - |
| J2 | 2-Pin 2.54mm Header (Output) | *Your LCSC Part No.* | https://www.lcsc.com/search?q=2.54mm%20Header | 1 | - | - |
| PCB | 2-Layer PCB | Manufactured by JLCPCB | https://jlcpcb.com | 1 | $4.00 | $4.00 |
| Assembly | SMT Assembly Service | JLCPCB | https://jlcpcb.com | 1 | $0.26 | $0.26 |
| Components (6 Items) | Component Cost | JLCPCB | https://jlcpcb.com | 1 | $0.86 | $0.86 |
| Setup Fee | PCBA Setup | JLCPCB | https://jlcpcb.com | 1 | $8.24 | $8.24 |
| Stencil | Stainless Steel Stencil | JLCPCB | https://jlcpcb.com | 1 | $1.55 | $1.55 |
| Extended Components Fee | Extended Parts Charge | JLCPCB | https://jlcpcb.com | 1 | $9.27 | $9.27 |
| Nitrogen Reflow Soldering | Reflow Service | JLCPCB | https://jlcpcb.com | 1 | $0.91 | $0.91 |
| **Total Manufacturing Cost** |  |  |  |  |  | **$25.09** |

> **Note:** Shipping cost is **not included** in the total manufacturing cost.
# Images

## Schematic

<p align="center">
<img src="https://github.com/user-attachments/assets/ad006797-5619-4027-81ed-8854ae86cf18" width="900">

</p>

---

## PCB Layout

<p align="center">
<img src="https://github.com/user-attachments/assets/1ad3dfcb-de76-4c07-8217-2c73dbc2181e" width="900">

</p>

---

## 3D View

<p align="center">
<img src="https://github.com/user-attachments/assets/6068f21e-874f-4195-b82b-6594db702598" width="900">

</p>

---



# Where you can use it

- ESP32 development board
- OLED display
- Bluetooth modules
- Sensors
- Robotics projects
- IoT devices
- DIY electronics



# License
You can use it, change it and make it better. Feel free :)


Made by hacker for hacker
