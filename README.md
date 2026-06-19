# Arduino Dual Stepper Motor Controller

A comprehensive guide to building a custom PCB for controlling two NEMA 17 stepper motors using Arduino, PCF8574 I2C expander, and L298N motor drivers.

## 📋 Project Overview

This project provides everything you need to assemble a professional stepper motor control system:
- **Custom PCB** (100mm × 150mm, 2-layer FR-4)
- **Complete Schematics** with full component specifications
- **PCB Layout Guide** with thermal management and manufacturing specs
- **Assembly Video Guide** (12-part video production script)
- **Bill of Materials** with part numbers and suppliers
- **Arduino Code Examples** for I2C and motor control

## 🎯 Key Features

✅ Controls two independent NEMA 17 stepper motors
✅ I2C communication via PCF8574 expander (8 GPIO pins)
✅ Dual L298N H-bridge drivers (2A per coil, 12V motor supply)
✅ Integrated thermal management with heatsink calculations
✅ Professional PCB design with power distribution optimization
✅ Full assembly instructions and troubleshooting guide
✅ Real-world application examples
✅ Expandable to 4+ motors with additional PCF8574 expanders

## 📁 Project Files

### Core Documentation
- **`Arduino_Stepper_Motor_Control.sch`** - Fusion 360 compatible schematic with full component details
- **`PCB_Layout_Suggestions.md`** - 20-section comprehensive PCB design guide
- **`Assembly_Video_Guide.md`** - 12-part video production script (40-50 minutes)
- **`Bill_of_Materials.csv`** - Complete parts list with values and suppliers

### Arduino Code
- **`code/01_I2C_Scanner.ino`** - Detect I2C devices on bus
- **`code/02_PCF8574_Basic_Control.ino`** - Basic motor control example
- **`code/03_Stepper_Full_Step.ino`** - Full-step motor sequence
- **`code/04_Stepper_Half_Step.ino`** - Half-step smooth motor sequence
- **`code/05_Dual_Motor_Synchronized.ino`** - Synchronized dual motor control

### Resources
- **`docs/Wiring_Diagram.txt`** - Complete wiring reference
- **`docs/Electrical_Specifications.md`** - Power, voltage, and current specs
- **`docs/Troubleshooting_Guide.md`** - Common issues and solutions

## 🔧 Component List (Summary)

| Component | Qty | Value | Notes |
|-----------|-----|-------|-------|
| Arduino Uno/Nano | 1 | - | Microcontroller |
| PCF8574 | 1 | I2C Expander | 8 GPIO outputs |
| L298N Motor Driver | 2 | 12V/2A | H-bridge drivers |
| Stepper Motor NEMA 17 | 2 | 12V | Bipolar stepper |
| Capacitor | 1 | 1000µF/16V | Bulk supply decoupling |
| Capacitor | 2 | 100nF/16V | IC decoupling |
| Resistor | 2 | 4.7kΩ | I2C pull-ups |
| Diode | 8 | 1N4007 | Back-EMF protection |
| Heatsink | 2 | TO-220 | L298N thermal management |
| Connector | 1 | 2-pin Terminal | 12V power input |
| Header | 2 | 4-pin 0.1" | Motor outputs |

**Full BOM with part numbers in `Bill_of_Materials.csv`**

## 📐 PCB Specifications

```
Board Size:         100mm × 150mm (4" × 6")
Layers:             2-layer FR-4
Copper Weight:      1 oz/sq ft
Thickness:          1.6mm ±0.15mm
Solder Mask:        Green or Black
Surface Finish:     HASL or ENIG

Trace Width:        8 mil minimum, 24+ mil for power
Via Diameter:       0.3mm (12 mil) minimum
Clearance:          10 mil signal-to-signal, 15 mil to edge

Manufacturer:       JLCPCB, PCBWay, Seeed Studio
Lead Time:          5-14 days
Cost per Unit:      $2-5 (for 5-10 boards)
```

## 🎬 Assembly Guide

The project includes a complete **12-part video production guide** covering:

1. **Introduction & Overview** (2-3 min) - Project goals, BOM, tools, safety
2. **Preparation & Testing** (3-4 min) - PCB inspection, component verification
3. **Soldering Basics** (4-5 min) - Proper technique, common mistakes, desoldering
4. **Assembly Part 1** (6-8 min) - Resistors, capacitors, diodes installation
5. **Assembly Part 2** (7-9 min) - Terminal blocks, connectors, IC sockets
6. **Assembly Part 3** (6-8 min) - Arduino, PCF8574, L298N installation, pre-power test
7. **Heatsink Installation** (3-4 min) - Thermal management, mounting procedure
8. **Power-On & Testing** (5-6 min) - Initial power-on, voltage verification, I2C testing
9. **Final Assembly & Enclosure** (4-5 min) - Enclosure selection, cable management
10. **Advanced Topics** (6-8 min) - I2C troubleshooting, motor control, optimization
11. **Maintenance & Care** (2-3 min) - Preventive maintenance, repair procedures
12. **Showcase & Next Steps** (3-4 min) - Real-world applications, system expansion

**Total Runtime: 40-50 minutes** (can be split into individual videos or one comprehensive guide)

See `Assembly_Video_Guide.md` for complete scripts and production instructions.

## 💡 Real-World Applications

This system is perfect for:
- **3D Printers** - XY axis motor control
- **CNC Machines** - Multi-axis positioning
- **Robotic Arms** - Joint angle control
- **Laser Engravers** - Precision beam positioning
- **Automated Systems** - Industrial automation
- **Robotics Projects** - Mobile robot control
- **Educational** - Learn microcontroller design

## 🔌 Quick Wiring Reference

### I2C Bus (5V Logic)
```
Arduino A4 (SDA) ----[4.7kΩ Pull-up]---- +5V
         ↓
PCF8574 Pin 6 (SDA)

Arduino A5 (SCL) ----[4.7kΩ Pull-up]---- +5V
         ↓
PCF8574 Pin 5 (SCL)
```

### Motor Driver Connections
```
PCF8574 P0-P3 → L298N #1 IN1-IN4 → NEMA 17 Motor 1
PCF8574 P4-P7 → L298N #2 IN1-IN4 → NEMA 17 Motor 2

External 12V PSU → L298N VCC pins
All GND connected together (Arduino, PSU, L298N)
```

## 📚 Getting Started

### For Assembly:
1. Order PCB from JLCPCB or similar (upload Gerber files)
2. Order components from BOM (Digi-Key, Mouser, Amazon)
3. Follow Assembly_Video_Guide.md step-by-step
4. Test with Arduino code examples

### For Code Development:
1. Install Arduino IDE (arduino.cc)
2. Install PCF8574 library ("Manage Libraries" → search "PCF8574")
3. Upload `01_I2C_Scanner.ino` to verify I2C communication
4. Modify code examples for your specific needs

### For PCB Customization:
1. Open `Arduino_Stepper_Motor_Control.sch` in Fusion 360
2. Use PCB_Layout_Suggestions.md for layout guidelines
3. Export Gerber files for fabrication

## 🚀 Next Steps / Expansions

- Add wireless control (Bluetooth HC-05)
- Integrate WiFi connectivity (ESP8266/ESP32)
- Add sensor feedback (limit switches, encoders)
- Implement closed-loop control
- Scale to 4+ motor system
- Add stepper motor current limiting
- Implement speed ramping/acceleration

## ⚠️ Important Safety Notes

- **Soldering Iron**: Reaches 350-400°C - handle with care
- **12V Power**: Use proper PSU, maintain common ground
- **Motor Current**: 2A per phase - ensure adequate wire gauge
- **Back-EMF**: Use freewheeling diodes on motor outputs
- **Thermal Management**: Heatsinks are MANDATORY for continuous operation
- **Testing**: Always verify polarity before applying power

## 📝 License

MIT License - Feel free to use, modify, and distribute for personal and commercial projects.

## 🤝 Contributing

Found an issue? Have improvements? Please:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request
4. Share your project builds!

## 📧 Support & Questions

If you have questions:
- Check Troubleshooting_Guide.md
- Review Assembly_Video_Guide.md for detailed procedures
- Check Arduino Forums or r/arduino community
- Open an issue in this repository

## 📞 Contact

**Repository Owner**: kiwi5754
**Created**: June 2026
**Last Updated**: June 2026

---

**Happy Building! 🎉**

If you build this project, please share your results! Post photos/videos to the discussions or create a PR with your modifications.
