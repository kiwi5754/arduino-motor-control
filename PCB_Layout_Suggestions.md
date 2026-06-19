# PCB Layout Suggestions for Arduino Dual Stepper Motor Controller

## Project Overview
**Application:** Dual NEMA 17 Stepper Motor Control via Arduino + PCF8574 I2C Expander + 2x L298N Drivers
**Board Size Estimate:** 100mm x 150mm (4" x 6") - 2-layer standard PCB
**PCB Layers:** 2-layer minimum (Power + Ground plane recommended for cleaner layout)

---

## 1. LAYOUT ZONES & SEPARATION STRATEGY

### Zone A: Logic Control Section (Upper Left)
- **Arduino Microcontroller** (DIP-28 or SMD)
- **PCF8574 I2C Expander** (DIP-16 or SMD)
- **I2C Pull-up Resistors (2x 4.7kΩ)**
- **Decoupling Capacitors (100nF x2)**

### Zone B: Power Distribution Section (Lower Left)
- **12V Input Connector** (2-pin terminal block)
- **5V Regulator** (if not using Arduino's built-in)
- **1000µF Bulk Capacitor** (12V side)
- **Ground Distribution Bus**

### Zone C: Motor Driver Section (Right Side)
- **L298N Motor Driver #1** (20-pin DIP or SMD)
- **L298N Motor Driver #2** (20-pin DIP or SMD)
- **Freewheeling Diodes** (1N4007 x8 total)
- **Output Terminal Blocks** (for motor connections)

### Zone D: Connector Section (Front Edge)
- **Arduino Programming Header** (6-pin ISP or serial)
- **Motor Output Connectors** (2x 4-pin headers or terminal blocks)
- **Power Input/Output**

---

## 2. COMPONENT PLACEMENT GUIDELINES

### Critical Placement Rules

#### 2.1 Arduino Microcontroller (MCU1)
```
Position: Top-left area
Orientation: Notch pointing toward left edge
Spacing: Leave 10mm clearance on left side for USB connector
```
- Keep A4 (SDA) and A5 (SCL) traces SHORT and CLOSE together
- Route I2C traces AWAY from high-current motor paths
- Position 100nF decoupling cap WITHIN 10mm of VCC pin
- Place GND via directly under multiple pin feet

#### 2.2 PCF8574 I2C Expander (EXP1)
```
Position: Top-center, directly above Zone C
Orientation: Pin 1 (A0) toward the left
Spacing: 15mm from Arduino
```
- I2C bus (SCL/SDA) MUST run in parallel traces
- Keep I2C traces on SAME layer if possible
- Route I2C with GND return traces very close (pair traces)
- Place pull-up resistors within 15mm of SCL/SDA pins
- Add 100nF decoupling cap VERY close to VCC pin

#### 2.3 L298N Motor Drivers (DRIVER1 & DRIVER2)
```
Position: Right side, vertically stacked or side-by-side
Spacing: 20mm between DRIVER1 and DRIVER2
Orientation: Pin 1 at bottom-left for both
```
- **CRITICAL:** Mount with heatsink pads facing DOWN (PCB bottom)
- Leave 5mm clearance on all sides for heatsink mounting
- Mount heatsinks on PCB bottom SEPARATE from component side
- Use thermal vias (0.3mm diameter, multiple) under each driver
- Keep output traces SHORT (under 25mm) to motors
- Keep input traces SHORT (under 15mm) from PCF8574

---

## 3. TRACE ROUTING STRATEGY

### 3.1 Power Distribution (12V Motor Power)
```
Recommended Trace Width: 24 mil (0.6mm) MINIMUM
Actual Recommended: 32-40 mil (0.8-1.0mm) for lower resistance
Current: 2A per phase × 4 phases = 8A worst-case
Voltage Drop Target: <0.3V max
```

### 3.2 Logic Signal Distribution (5V)
```
Recommended Trace Width: 10 mil (0.25mm) MINIMUM
Actual Recommended: 12-16 mil (0.3-0.4mm)
Current: <100mA total per line
```

### 3.3 Ground Distribution (GND)
**Option 1 (2-layer, NO ground plane):**
- Use wide GND traces (20-32 mil)
- Create GND bus running full length of board
- Multiple vias connecting GND traces between layers

**Option 2 (2-layer, WITH ground plane - RECOMMENDED):**
- Dedicate entire Layer 2 (bottom) to continuous GND plane
- Fill all unused copper with GND on Layer 1 (top)
- Use multiple vias to connect Layer 1 GND fills to Layer 2 plane

---

## 4. THERMAL MANAGEMENT & HEATSINKING

### L298N Driver Heat Dissipation
```
Worst-case power dissipation per driver: 4W
Junction temperature rise: ΔT = P × θJA
Without heatsink: ~80°C rise (EXCEEDS SAFE OPERATING RANGE)
With heatsink: ~20°C rise (acceptable)
```

### Heatsink Specifications
```
Required thermal resistance: < 1.5°C/W per driver
Recommended: Aluminum fin heatsinks rated 1.0°C/W
Mounting: TO-220 style heatsinks (4 drivers per large heatsink)
Orientation: Mounted on PCB bottom (away from components)
Size per driver: ~40mm × 30mm × 20mm
```

### Thermal Via Design
```
Vias under L298N heatsink pads:
  Diameter: 0.4mm (for better thermal contact)
  Spacing: 3-4mm grid pattern
  Quantity: 10-15 vias per driver
  Target: Maximize bottom copper contact to heatsink
```

---

## 5. MANUFACTURING CONSIDERATIONS

### DFM (Design for Manufacturability)

#### PCB Stack-up
```
Layer 1:    Copper (1 oz/sq ft) - Signals
Dielectric: FR-4, 0.6mm nominal
Layer 2:    Copper (1 oz/sq ft) - Ground + Return paths
```

#### Trace Design Rules
```
Minimum trace width:     8 mil (0.2mm)
Minimum trace spacing:   8 mil (0.2mm)
Minimum via hole:        6 mil (0.15mm)
Minimum via diameter:    12 mil (0.3mm)
Via annular ring:        5 mil (0.125mm)
```

### Cost Optimization
```
✓ Standard 2-layer PCB (not 4-layer)
✓ Standard trace widths (minimize impedance control costs)
✓ Via-in-pad allowed (no cost increase)
✓ No blind/buried vias (reduces cost)
✓ Standard FR-4 material (commodity cost)
✓ Standard solder mask color (green) - black for heat dissipation
```

---

## 6. PCB DIMENSIONS & SPECIFICATIONS

### Recommended Board Size: 100mm × 150mm (4" × 6")

### Mounting Holes
```
Position: 4 corners, 5mm inset from edges
Diameter: 3.2mm (for M3 standoffs)
Clearance: 25mm from any trace
Solder Mask: 5mm keepout around holes
```

### Final PCB Manufacturing Specs

```
PCB Specification Sheet:
-----------------------
Board Size:          100mm × 150mm (4" × 6")
Layer Count:         2-Layer (FR-4)
Copper Weight:       1 oz/sq ft (both sides)
Thickness:           1.6mm ±0.15mm standard
Solder Mask:         Green (or Black for thermal benefit)
Silkscreen:          White, bottom side
Surface Finish:      HASL (Hot Air Solder Leveling)
                     or ENIG (if hand-soldering multiple times)

Via Specifications:
  Minimum Via:       0.3mm diameter, 0.15mm hole
  Via Spacing:       10mm high-current, 25mm standard

Trace Specifications:
  Minimum Width:     8 mil (0.2mm)
  Minimum Spacing:   8 mil (0.2mm)
  Power Traces:      24-40 mil (0.6-1.0mm)
  Signal Traces:     10-20 mil (0.25-0.5mm)

Manufacturer:        JLCPCB, PCBWay, Seeed Studio
Lead Time:           5-14 days
Cost per Unit:       $2-5 (for 5-10 boards)
```

---

## 7. PCB LAYOUT CHECKLIST

### Pre-Layout
- [ ] BOM finalized with all component values
- [ ] IC datasheets reviewed for pin functions
- [ ] Power requirements calculated (5V rail, 12V rail)
- [ ] Thermal analysis completed (heatsink sizing)

### During Layout
- [ ] Placed Arduino in upper-left zone
- [ ] Placed PCF8574 in upper-center zone
- [ ] Placed L298N drivers on right side with heatsink clearance
- [ ] I2C traces routed in parallel, short, isolated
- [ ] Motor control traces grouped (P0-P3, P4-P7)
- [ ] Power traces routed with 24+ mil width
- [ ] Ground distribution network created (plane or wide traces)
- [ ] All vias placed appropriately
- [ ] Thermal vias under L298N drivers (10-15 per driver)

### Post-Layout (Before Manufacturing)
- [ ] Design Rule Check (DRC) completed with no errors
- [ ] Electrical connectivity verified (netlist check)
- [ ] Trace width check (8 mil minimum, 24+ mil for power)
- [ ] Via spacing check (10mm high-current, 25mm standard)
- [ ] Clearance check (10 mil signal-to-signal, 15 mil to edge)
- [ ] Pad size verification (adequate for hand soldering if needed)
- [ ] Silkscreen legibility check (component labels clear)
- [ ] Gerber files generated and reviewed
- [ ] Copper area confirmed (GND fill adequate)
- [ ] No unconnected copper islands
- [ ] Solder mask defined (1 mil clearance from pads)

---

## 8. RECOMMENDED PCB DESIGN SOFTWARE

### Free/Open-Source Options
- **KiCad** (Recommended): Full-featured, excellent for this project
- **EasyEDA**: Cloud-based, integrated libraries
- **Fritzing**: Beginner-friendly, visual approach

### Professional Options (if using Fusion 360)
- **Fusion 360 CAM**: PCB design plugin
- **Autodesk Eagle**: Industry-standard schematic to PCB
- **Altium Designer**: Professional-grade (expensive)

---

## 9. PROTOTYPE BOARD OPTIONS

### Option A: Custom PCB Manufacturing (Recommended)
```
Vendor: JLCPCB, PCBWay, Seeed Studio
Lead time: 5-14 days
Cost per unit: $2-5 (for 5-10 boards)
Quality: Professional, ready to assemble
```

### Option B: Breadboard Prototype (Not Recommended)
```
Reason: Motor current (2A) exceeds breadboard capacity
Risk: Overheating, poor connections, safety hazard
```

### Option C: Perfboard / Prototype Board
```
Size: 100mm × 150mm perfboard (2.54mm pitch)
Advantages: Reusable, quick to assemble
Disadvantages: Time-consuming, larger than PCB
```

---

For detailed section-by-section layout guidance, trace routing examples, signal integrity analysis, and complete manufacturing specifications, see the extended PCB_Layout_Suggestions.md document in the docs folder.
