# Raymote — Live IR Protocol Sniffer & Timing Analyzer

**Raymote** is a standalone hardware/software infrared (IR) protocol sniffer, timing analyzer, and packet replayer with a 16x2 character LCD readout and calculator-style physical interface.

Point any unknown remote control at the device to capture raw microsecond mark/space durations using a hardware **RMT (Remote Control Transceiver)** peripheral, classify the framing standard via a deterministic **Finite State Machine (FSM)**, and inspect the decoded hex address, command, and carrier duty cycle directly on the 16x2 LCD. Captured packets can optionally be stored and replayed using the exact captured framing and duty cycle.

---

## Key Features

- **Microsecond Timing Capture (RMT RX):** Records raw mark (pulse) and space (gap) durations directly in hardware without CPU bit-banging jitter.
- **FSM Protocol Classifier:** Identifies common consumer and HVAC IR framing standards in real time:
  - **NEC** (Standard & Extended 32-bit framing + repeat codes)
  - **Sony SIRC** (12-bit, 15-bit, and 20-bit pulse-width encoded frames)
  - **Philips RC5** (14-bit Manchester / bi-phase encoded frames with toggle bit)
  - **Raw HVAC Frames** (Long, vendor-specific air conditioner / climate-control packets captured as raw timing sequences)
- **Live 16x2 LCD Readout:** Displays the detected protocol, decoded hexadecimal address and command (or raw frame length/checksum summary), and carrier duty cycle.
- **Capture & Replay (RMT TX):** Save captured frames into memory slots and retransmit them with matching framing, bit timing, and carrier duty cycle.

---

## System Architecture

```mermaid
flowchart LR
    IR_RX["IR Receiver Front-End\n(Demodulated + Carrier Sense)"] --> RMT_RX["RMT RX Peripheral\n(Microsecond Mark/Space Capture)"]
    RMT_RX --> BUF["Raw Timing Buffer\n(Mark/Space Pairs in µs)"]
    BUF --> FSM["FSM Protocol Classifier\n(NEC / SIRC / RC5 / Raw HVAC)"]
    FSM --> LCD["16x2 Character LCD\n(Protocol, Hex Addr/Cmd, Duty %)"]
    BUF --> STORE["Packet Storage\n(Saved Frame Slots)"]
    FSM --> STORE
    STORE --> RMT_TX["RMT TX Peripheral\n(Carrier Modulator & Replay)"]
    RMT_TX --> IR_TX["IR LED Driver Stage"]
```

### Signal Processing Flow

1. **Capture:** The RMT RX channel triggers on the first incoming IR edge and logs alternating high/low durations (marks and spaces) in microseconds until an idle timeout threshold marks the end of the packet.
2. **Carrier & Duty Cycle Analysis:** Carrier pulse timing (from a raw/non-demodulated carrier-sense stage) determines the carrier duty cycle and frequency, while the demodulated envelope provides clean framing durations.
3. **FSM Classification:** The timing buffer is fed into a state machine that validates sync/AGC preambles and bit-period tolerances against NEC, Sony SIRC, and RC5 rules, falling back to **Raw HVAC** capture for long or proprietary frames.
4. **Display & Storage:** Results are formatted for the 16x2 LCD. The user can inspect raw timing stats, save the packet to a slot, or trigger immediate replay via the RMT TX channel.

---

## Supported Framing Standards

| Protocol | Sync / Header | Bit Encoding | Typical Frame Size | Typical Carrier |
| :--- | :--- | :--- | :--- | :--- |
| **NEC** | ~9.0 ms mark + ~4.5 ms space (or ~2.25 ms space for repeat) | Pulse-distance | 32 bits (Addr + Cmd + Inverses) | 38 kHz |
| **Sony SIRC** | ~2.4 ms mark + ~600 µs space | Pulse-width | 12, 15, or 20 bits | 40 kHz |
| **Philips RC5** | Two start bits (`S1`, `S2`) + toggle bit | Manchester (bi-phase, ~889 µs half-bit) | 14 bits | 36 kHz |
| **Raw HVAC** | Variable / vendor-specific multi-block headers | Pulse-distance / proprietary | 64–200+ bits (raw timing buffer) | 38 kHz (typical) |

---

## 16x2 LCD Readout Layout

The 16x2 display is structured for single-glance diagnostics during live sniffing:

```text
+----------------+
|NEC   DC:33%  #1|   <- Line 1: Protocol tag, Carrier Duty Cycle, Slot / Status
|A:00FF  C:08F7  |   <- Line 2: Decoded Hex Address & Command (or Raw len/hash)
+----------------+
```

For long or unrecognized **Raw HVAC** packets that do not map to a single short address/command pair, Line 2 summarizes frame metrics (such as captured edge/bit count and packet checksum or slot index) while preserving the full microsecond buffer for replay:

```text
+----------------+
|HVAC  DC:33%  #2|
|RAW:112b  SAVED |
+----------------+
```

---

## Hardware Architecture

To support both clean protocol decoding and carrier duty cycle measurement/replay, the target hardware design consists of:

- **MCU with RMT Peripheral:** e.g., an ESP32-family microcontroller with multi-channel hardware RMT RX/TX support.
- **IR Receiver Front-End:**
  - *Demodulated IR Receiver* (e.g., 38 kHz bandpass receiver module) for reliable long-range mark/space envelope capture.
  - *Carrier-Sense IR Sensor* (e.g., raw photodiode/transistor or carrier-pass receiver such as TSMP58000) to measure carrier frequency and duty cycle directly, since standard demodulated receivers strip the carrier waveform.
- **16x2 Character LCD:** HD44780-compatible 16x2 display (parallel GPIO or I2C PCF8574 interface).
- **Keypad / Tactile Controls:** Calculator-style keys for mode switching (`SNIFF` / `INSPECT` / `SAVE` / `REPLAY`), slot selection, and scrolling timing details.
- **IR Transmitter Stage:** High-output 940 nm IR LED driven via an NPN transistor or N-channel MOSFET driven by the RMT TX pin.

---

## Operating Workflow

1. **Sniff Mode:** Aim any remote at the IR sensor window and press a button. The LCD immediately updates with the detected standard, hex address/command, and carrier duty cycle.
2. **Inspect:** Step through captured packet details (bit count, raw header mark/space durations in µs, or repeat status) using the keypad.
3. **Save:** Store the active packet (decoded metadata + raw RMT timing items + measured duty cycle) into a numbered memory slot.
4. **Replay:** Select a saved slot and press **Replay** to drive the RMT TX modulator at the recorded framing, mark/space timings, and carrier duty cycle.

---

## Project Status

This repository is currently initialized with the project specification and documentation. Firmware modules (RMT RX/TX drivers, FSM decoder, LCD UI, keypad handler, and packet storage) and hardware schematics/pinouts will be added as implementation progresses.
