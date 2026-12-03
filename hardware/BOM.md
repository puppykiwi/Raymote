# Raymote Hardware Bill of Materials (ESP32-C3)

This Bill of Materials (BOM) targets an **ESP32-C3** implementation of **Raymote**. It is designed around the ESP32-C3's hardware constraints: **2 dedicated RMT TX channels + 2 dedicated RMT RX channels**, **3.3V GPIO logic**, and a compact GPIO budget.

---

## 1. Core Compute & Display

| Qty | Component | Recommended Part / Spec | Purpose & ESP32-C3 Notes |
| :-: | :--- | :--- | :--- |
| 1 | **ESP32-C3 Development Board** | ESP32-C3-WROOM-02 module | Runs the FSM decoder, LCD UI, storage (NVS/LittleFS), and hardware **RMT** (2× RX + 2× TX channels). |
| 1 | **16x2 Character LCD (I2C)** | HD44780 16x2 LCD + **PCF8574 I2C backpack** (3.3V native *or* standard 5V) | Displays protocol, hex addr/cmd, and duty cycle using only **2 GPIOs** (SDA/SCL), preserving scarce ESP32-C3 pins. |
| 1 | **I2C Logic Level Shifter** *(if using 5V LCD)* | 4-ch bidirectional MOSFET shifter (**BSS138**) | Protects non-5V-tolerant ESP32-C3 GPIOs when driving a standard 5V PCF8574 LCD backpack (omit if using a native 3.3V 16x2 LCD). |

---

## 2. IR Receiver Front-End (Dual-Channel RMT RX)

Using both ESP32-C3 RMT RX channels allows simultaneous capture of clean framing envelopes and raw carrier pulses:

| Qty | Component | Recommended Part / Spec | Purpose & ESP32-C3 Notes |
| :-: | :--- | :--- | :--- |
| 1 | **Demodulated IR Receiver** | **Vishay TSOP38238** (or TSOP34838), 2.5V–5.5V, 38 kHz | Feeds **RMT RX Ch 1** with clean, noise-filtered mark/space envelope timings (works natively at 3.3V). |
| 1 | **Carrier-Sense IR Receiver** | **Vishay TSMP58000** (or TSMP1138), 2.5V–5.5V, 20–60 kHz passband | Feeds **RMT RX Ch 2** with un-demodulated carrier bursts to measure **carrier frequency and duty cycle** directly. |

> **Alternative to TSMP58000:** A fast 940 nm PIN photodiode (e.g., **BPV10NF** / **BPW34**) paired with a high-speed transimpedance amplifier / comparator (e.g., **TLV3501** or **LM393**), though `TSMP58000` is a single 3-pin drop-in solution.

---

## 3. IR Transmitter Stage (RMT TX Replay)

ESP32-C3 GPIOs source/sink limited current (typically ≤ 20–40 mA max), so an external transistor stage is required for practical IR replay range:

| Qty | Component | Recommended Part / Spec | Purpose & ESP32-C3 Notes |
| :-: | :--- | :--- | :--- |
| 1–2 | **940 nm High-Power IR LED** | **Vishay TSAL6100** (narrow beam) or **TSAL6200** (medium beam) | Replays saved packets via **RMT TX Ch 0** modulated at the captured carrier frequency and duty cycle. |
| 1 | **Logic-Level N-MOSFET** *(or NPN BJT)* | **AO3400A** / **IRLML2502** (SOT-23) or **2N2222A** / **SS8050** (TO-92) | Switches 100–250 mA IR LED pulses cleanly from a 3.3V GPIO (avoid standard `2N7000`, which has high $R_{DS(on)}$ at 3.3V). |
| 1 | **IR LED Current-Limiting Resistor** | **18 Ω – 33 Ω**, 0.5 W (for 5V rail) *or* **10 Ω – 15 Ω** (for 3.3V rail) | Sets peak LED pulse current (~100–150 mA). |
| 1 | **Gate / Base Resistor** | **220 Ω – 1 kΩ**, 0.25 W | Limits GPIO transient current (use 220 Ω for MOSFET gate; ~470 Ω–1 kΩ for BJT base). |
| 1 | **Gate Pull-Down Resistor** | **10 kΩ**, 0.25 W | Keeps the IR LED off while the ESP32-C3 boots or resets. |

---

## 4. User Input (Calculator-Style Controls)

Choose **one** of the following depending on how full-featured the calculator interface is:

| Option | Components | GPIO Usage | Best For |
| :--- | :--- | :--- | :--- |
| **Option A: Direct Tactile Keys** | 4–5× **6×6 mm Tactile Pushbuttons** (`MODE`, `PREV`, `NEXT`, `SAVE`, `REPLAY`) | 4–5 GPIOs (internal pull-ups) | Minimal breadboard / compact sniffer build |
| **Option B: Resistor-Ladder Keypad** | 4–8× Tactile Pushbuttons + precision **1% resistors** (1 kΩ–10 kΩ ladder) | **1 ADC1 GPIO** (`GPIO0`–`GPIO4`) | Saving GPIOs on minimal pinout boards |
| **Option C: Full Calculator Matrix** | **4×4 Matrix Keypad** + **PCF8574** or **MCP23017** I2C I/O expander | **0 extra GPIOs** (shares LCD I2C bus) | Full calculator layout (slot numbers + menus) |

---

## 5. Power, Decoupling & Prototyping Passives

| Qty | Component | Recommended Part / Spec | Purpose |
| :-: | :--- | :--- | :--- |
| 2 | **100 Ω Resistors** | 0.25 W | Series RC supply filter for `TSOP38238` and `TSMP58000` `VCC` (per Vishay datasheet). |
| 2 | **4.7 µF – 47 µF Capacitors** | Electrolytic or ceramic (≥ 10V) | Decouples IR receiver `VCC` lines to prevent false triggers from supply noise. |
| 1 | **100 µF Capacitor** | Electrolytic (≥ 10V) | Bulk decoupling across the IR LED supply rail (`5V`/`VBUS`) for high-current pulses. |
| 2 | **100 nF (0.1 µF) Capacitors** | Ceramic X7R | Local high-frequency decoupling near LCD/expander and receivers. |
| 2 | **4.7 kΩ Resistors** | 0.25 W | External I2C pull-ups for `SDA` / `SCL` (verify whether your LCD backpack already includes pull-ups). |
| 1 | **Prototyping & Wiring** | Solderless breadboard or perfboard, 2.54 mm pin headers, jumper wires | Assembly and testing. |
| 1 | **Power Supply** | **USB-C cable** (5V) *(optional: 1S LiPo + TP4056 + 3.3V LDO such as AP2112K-3.3)* | Powers the ESP32-C3 dev board, 5V LCD rail, and IR TX stage. |

---

## 6. Suggested ESP32-C3 Pin Budget

ESP32-C3 boards typically expose `GPIO0`–`GPIO10`, `GPIO18`/`GPIO19` (USB D-/D+), and `GPIO20`/`GPIO21` (UART0). To avoid boot/flashing conflicts, **avoid strapping pins (`GPIO2`, `GPIO8`, `GPIO9`)** for outputs and **reserve `GPIO18`/`GPIO19`** for USB Serial/JTAG:

| Function | ESP32-C3 Peripheral | Suggested GPIO | Notes |
| :--- | :--- | :--- | :--- |
| **IR Envelope In** | RMT RX (Ch 2) | `GPIO6` | Connected to `TSOP38238` `OUT` |
| **IR Carrier In** | RMT RX (Ch 3) | `GPIO7` | Connected to `TSMP58000` `OUT` |
| **IR LED Out** | RMT TX (Ch 0) | `GPIO3` | Drives MOSFET gate / BJT base (with 10 kΩ pull-down) |
| **LCD (+ Keypad Expander)** | I2C `SDA` | `GPIO4` | Via BSS138 level shifter if LCD is 5V |
| **LCD (+ Keypad Expander)** | I2C `SCL` | `GPIO5` | Via BSS138 level shifter if LCD is 5V |
| **Direct Buttons / ADC Keys** | GPIO / ADC1 | `GPIO0`, `GPIO1`, `GPIO10` | Safe general-purpose I/O (`GPIO0`–`GPIO4` support ADC1) |
