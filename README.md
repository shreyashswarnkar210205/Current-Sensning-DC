# Low-Side MOSFET Switch with INA219 Current Monitoring

This project is a **low-side power switching PCB** with **real-time current measurement** using the **INA219 current-sense IC**.  
It is designed to safely switch DC loads (motors, relays, solenoids, LED strips, etc.) while continuously monitoring load current and bus voltage over **I²C**.

The design focuses on **correct current paths, protection, and PCB layout practices** used in real-world embedded hardware.

---

## 🔧 Key Features

- Low-side N-channel MOSFET switching
- Logic-level gate control (3.3V / 5V compatible)
- Accurate current sensing using shunt resistor + INA219
- I²C digital interface for current & voltage monitoring
- Flyback diode for inductive load protection
- Bulk and local decoupling capacitors
- Gate protection (series + pulldown resistor)
- Dedicated gate test point for debugging
- Screw terminals for power and load connections

---

## ⚙️ Block Diagram

+12V ── Load ── MOSFET ── Shunt ── GND
│
INA219
│
I²C (SDA/SCL)
│
MCU

---

## 🔌 Electrical Specifications

| Parameter | Value |
|---------|------|
| Input Supply | 12V DC |
| Logic Supply | 3.3V |
| Switching Type | Low-side |
| Control Interface | GPIO |
| Monitoring Interface | I²C |
| Current Sense Method | Low-side shunt |

---

## 🧠 Design Overview

### Low-Side Switching
The load is connected to +12V, and the MOSFET switches the **ground side**.  
This topology is simple, reliable, and ideal for MCU-controlled loads.

### MOSFET (AO3400A)
- Logic-level N-channel MOSFET
- Fully enhanced at 3.3V gate drive
- Low RDS(on) for reduced conduction loss
- Suitable for PWM and DC switching

### Gate Network
- **Series resistor (220Ω)** limits gate charging current and reduces ringing
- **Pulldown resistor (10kΩ)** ensures MOSFET remains OFF during reset or floating input
- **Test point** provided for gate signal probing

---

## 🔋 Current Sensing with INA219

### Shunt Resistor
- 0.1Ω low-value resistor placed **after MOSFET and before ground**
- Produces a small voltage drop proportional to load current

### INA219
- Measures differential voltage across the shunt
- Calculates current and bus voltage internally
- Provides digital readings over I²C
- Address configured using A0/A1 pins (default: 0x40)

### Kelvin Sensing
- INA219 IN+ and IN− pins are routed **directly to shunt pads**
- Load current does not flow through sense traces
- Ensures accurate and noise-free measurement

---

## 🛡 Protection & Stability

- **Flyback diode (1N5819)** protects MOSFET from inductive voltage spikes
- **Bulk capacitor** smooths supply transients during switching
- **Local decoupling capacitor (0.1µF)** placed near INA219 VCC pin
- Wide copper and short current loops for high-current paths

---

## 🖥 PCB Design Considerations

- High-current path routed first and kept short and wide
- Shunt resistor placed immediately after MOSFET source
- Bottom layer recommended as a solid ground plane
- Analog sensing traces kept short and isolated from load currents
- Gate and I²C signals routed away from power switching paths

---

## 🧾 Bill of Materials (BOM)

| Reference | Component | Value |
|---------|----------|------|
| Q1 | N-Channel MOSFET | AO3400A |
| R4 | Shunt Resistor | 0.1Ω |
| U1 | Current Sense IC | INA219 |
| D2 | Flyback Diode | 1N5819 |
| R7 | Gate Resistor | 220Ω |
| R2 | Gate Pulldown | 10kΩ |
| R5, R6 | I²C Pull-ups | 4.7kΩ |
| C1 | Bulk Capacitor | 47µF |
| C2 | Decoupling Capacitor | 0.1µF |
| J1 | Power Input | Screw Terminal |
| J2 | Load Output | Screw Terminal |
| J4 | Control / I²C | Pin Header |
| TP1 | Test Point | Gate Node |

---

## 📘 Learning Outcomes

- Understanding low-side MOSFET switching
- Safe handling of inductive loads
- Practical current sensing using INA219
- Importance of shunt placement and Kelvin routing
- Mixed-signal PCB layout best practices
- Designing hardware suitable for MCU monitoring

---

## 🚀 Applications

- Smart power switches
- Motor and relay drivers
- Load monitoring systems
- Battery-powered devices
- Embedded power management boards

---

## 🔮 Future Improvements

- Over-current protection logic in firmware
- PWM-based load control
- High-side current sensing variant
- Multiple INA219 devices on same I²C bus
- Integration with data logging or cloud monitoring

---

## 📄 Author

Designed using **KiCad** as part of a hands-on embedded hardware learning project focused on power electronics and current sensing.

---

## 📜 License

This project is intended for educational and personal use.
