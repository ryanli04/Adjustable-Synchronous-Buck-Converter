# Adjustable Synchronous Buck Converter

A synchronous buck converter built around the Analog Devices [LTC3624](https://www.analog.com/en/products/ltc3624.html) and designed in KiCad 10. The first version is a fixed 12 V to 5 V, 2 A supply. Later phases turn it into an adjustable supply with a live readout.

![3D render of the Phase 1 board](images/pcb_3d.png)

## Roadmap

| Phase | Goal | Status |
|---|---|---|
| 1 | Fixed 5 V / 2 A output from a 9 to 15 V input | Layout and simulation complete, ready to order |
| 2 | Potentiometer-adjustable output, 3 to 10 V | Planned |
| 3 | LCD showing voltage, current, power and temperature | Planned |

## Phase 1

### Specifications

| Parameter | Value |
|---|---|
| Input voltage | 9 to 15 V (12 V nominal) |
| Output | 5.0 V, 2 A max (10 W) |
| Switching frequency | 1 MHz |
| Operating mode | Pulse-skipping, for low output ripple at light load |

### Schematic

![Phase 1 schematic](images/schematic.png)

### Design highlights

- **Synchronous and monolithic:** the LTC3624 contains both power MOSFETs, so the converter needs only an inductor, capacitors and a feedback divider.
- **Output voltage:** set by R1 = 73.2 kΩ and R2 = 10 kΩ, giving V<sub>OUT</sub> = 0.6 V × (1 + R1/R2) = 4.99 V.
- **Inductor:** 6.8 µH gives about 25% ripple current at the 15 V maximum input. A smaller value would let the peak inductor current reach the regulator's 2.4 A minimum current limit once inductor tolerance and the slowest switching frequency are included, cutting the 2 A output short. The Coilcraft XAL5050 is rated for 6 A, well above the regulator's 3.6 A maximum current limit.
- **Feedforward capacitor:** C5 (180 pF) across R1 speeds up the control loop's response, roughly halving the output dip and overshoot during a load step.
- **Input protection:** the regulator's absolute maximum input is 17 V, close to the 15 V operating maximum. Plugging a live supply into ceramic input capacitors makes the input ring to nearly twice the supply voltage. A 100 µF electrolytic capacitor (C1), whose internal resistance damps the ringing, keeps the peak at about 15 V.

### Simulation

The design was verified in LTspice with Analog Devices' LTC3624 model.

![LTspice load-step and hot-plug results](images/simulation.png)

| Test | Result |
|---|---|
| Steady state, 12 V in, 2 A out | 4.99 V output, under 5 mV ripple, about 92% efficiency |
| Input range, 9 to 15 V, with inductor tolerance | Peak inductor current stays below the 2.4 A minimum current limit |
| Load step, 0.2 A to 2 A and back | Output stays within 4.80 to 5.17 V and settles in under 100 µs |
| Hot-plug, 15 V through 1 µH of cable | Input peaks at 15.1 V, versus 27 V without C1 |

### PCB

![3D render, top view](images/pcb_3d_top.png)

![Top copper layer and silkscreen](images/pcb_layout_top.png)

- 2 layers, 41.8 × 18.3 mm
- Laid out following the LTC3624 datasheet's layout guidelines: the input capacitor sits right against the VIN pins to keep the high-current switching loop small, the inductor sits directly over the SW pin, and the feedback divider is on the quiet side of the IC away from the switch node.
- All routing is on the top layer. The bottom layer is an unbroken ground plane, tied to a top-layer ground pour with stitching vias.
- Thermal vias under the IC's exposed pad carry heat into the ground plane.

### Bill of materials

| Ref | Value | Package | Part |
|---|---|---|---|
| U1 | LTC3624 buck regulator | DFN-8 3×3 mm | Analog Devices `LTC3624EDD#PBF` |
| L1 | 6.8 µH, 6 A saturation | 5.3 × 5.5 mm | Coilcraft `XAL5050-682MEC` |
| C1 | 100 µF 25 V aluminum electrolytic | 6.3 × 7.7 mm SMD | Panasonic `EEE-FK1E101XP` |
| C2 | 10 µF 25 V X7R | 1206 | |
| C3 | 2.2 µF 10 V X7R | 0805 | |
| C4 | 47 µF 16 V X5R/X7R | 1210 | |
| C5 | 180 pF 50 V C0G (feedforward) | 0603 | |
| R1 | 73.2 kΩ 1% | 0805 | |
| R2 | 10 kΩ 1% | 0805 | |
| R3 | 100 kΩ (power-good pull-up) | 0805 | |
| J1, J2 | 2-position screw terminal, 5.08 mm | | Phoenix Contact `1715721` |

## Repository structure

```
images/                          Renders and schematic used in this README
Buck_Converter/
  Buck_ConverterV1/
    Buck_ConverterV1.kicad_pro   KiCad project
    Buck_ConverterV1.kicad_sch   Schematic
    Buck_ConverterV1.kicad_pcb   PCB layout
    Buck_ConverterNew.kicad_sym  Project symbol library
    footprints.pretty/           Vendor LTC3624 footprints
    Buck_ConverterV1_sim.asc     LTspice simulation: steady state and load step
    Buck_ConverterV1_hotplug.asc LTspice simulation: hot-plug input transient
```

## References

- [LTC3624 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/36242fd.pdf)
- [Coilcraft XAL50xx inductor datasheet](https://www.coilcraft.com/getmedia/49bc46c8-4b2c-45b9-9b6c-2eaa235ea698/xal50xx.pdf)
