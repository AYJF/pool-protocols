# Hayward RS485 Protocols (Reverse-Engineered Overview)

Hayward is the **most fragmented ecosystem** of the three major pool vendors.  
Multiple incompatible buses exist depending on product generation, and reverse-engineering coverage is uneven.

---

# 🧠 System Overview

Hayward systems often combine **multiple protocols in the same installation**:

- AquaLogic / ProLogic (main automation bus)
- AquaRite (salt chlorinator)
- Variable-speed pumps (multiple control modes)
- OmniLogic (newer systems, mostly undocumented internally)

👉 You will often see **2–3 different protocols on the same pool system**

---

# 📊 Equipment Generations

| Era | Controller | Bus / Protocol | RE Coverage |
|-----|------------|----------------|------------|
| 2000–2010 | AquaLogic / ProLogic / AquaPlus | AQL RS485 (19200) | ✅ Decent |
| 2018+ | OmniHub / OmniPL | Internal RS485 + WiFi | ⚠️ Sparse |
| Standalone | AquaRite / AquaRite Pro | RS485 display bus | ✅ Good |
| Standalone | TriStar VS / EcoStar | RS485 + digital inputs | ⚠️ Partial |
| Heaters | H-Series / Universal H | Dry contact only | ❌ N/A |

---

# 📡 1. AquaLogic / ProLogic (AQL Bus)

## Physical Layer

- RS485, half-duplex
- **19200 baud, 8N1** (⚠️ faster than others)
- 4-wire cable:
  - +12V
  - GND
  - A
  - B

---

## Frame Format
10 02 TYPE CMD DATA... CRC_HI CRC_LO 10 03


### Notes

- DLE/STX/ETX framing
- **Byte stuffing:**  
  - `0x10 → 0x10 0x10`
- CRC = **16-bit sum (not real CRC)**  
- Sum includes `0x10 0x02`

---

## Frame Types

| TYPE | Direction | Meaning |
|------|----------|--------|
| `0x00 0x01` | Panel → Keypad | Probe |
| `0x00 0x02` | Keypad → Panel | ACK |
| `0x01 0x02` | Panel → Keypad | LCD text |
| `0x01 0x03` | Panel → Keypad | LED states |
| `0x00 0x03` | Keypad → Panel | Button press |
| `0x01 0x09` | Panel → Keypad | Long message |

---

## 💡 Key Insight (Very Important)

👉 The panel continuously sends **LCD text as ASCII**

Example:

POOL TEMP 78°F
AIR TEMP 71°F
SALT 3200 PPM
FILTER PUMP ON


### Strategy

- Parse `TYPE 0x01 CMD 0x02`
- Extract strings
- Use regex → build full system state

✔ No deep protocol decoding required  
✔ Extremely stable across firmware  

---

## 🎮 Control Strategy

- Impersonate a **keypad**
- Send **button press frames**

Example actions:
- Toggle pump
- Change temperature
- Switch modes

⚠️ No direct "set RPM" command  
→ You control the **UI, not the system logic**

---

# 🧂 2. AquaRite (Salt Chlorinator)

## Two Internal Buses

| Bus | Purpose |
|-----|--------|
| PCB ↔ Cell | Low-level (ignore) |
| PCB ↔ Display | ✅ Useful |

---

## Physical Layer

- RS485
- **9600 baud, 8N1**
- Half-duplex

---

## Frame Format
10 02 DEST CMD DATA... CHK 10 03


- 8-bit checksum
- No byte stuffing (usually)

---

## Commands

| CMD | Direction | Meaning |
|-----|----------|--------|
| `0x00` | Board → Display | Status push |
| `0x01` | Display → Board | Button press |
| `0x11` | Board → Display | Text |
| `0x21` | Board → Display | LED state |

---

## Status Payload

Includes:

- Salt PPM (u16 BE)
- Output %
- Water temperature
- Fault flags
- Cell polarity

---

## ⏱ Timing

- Status every **~250 ms**

---

## 💡 Best Integration Trick

👉 Tap the **display bus in listen-only mode**

✔ No transmission required  
✔ Instant access to:
- Salt
- Temperature
- Output %
- Faults  

👉 Easiest integration of any vendor

---

# ⚙️ 3. Variable Speed Pumps

## Control Modes

---

## Mode A: Display Cable (TTL)

- NOT RS485
- 4-wire TTL serial
- Proprietary
- ❌ Avoid

---

## Mode B: RS485 External Control

### Physical

- RS485
- 9600 baud

### Frame = AQL format

Commands:

| CMD | Meaning |
|-----|--------|
| `0x40` | Take control |
| `0x41` | Release |
| `0x44` | Set RPM |
| `0x45` | Set speed preset |
| `0x46` | Request status |
| `0x47` | Stop |

---

### Behavior

- Must poll ≥ 1 Hz
- RPM range: ~600–3450

---

## Mode C: Digital Inputs (Recommended)

- Pins: S1–S4
- Each selects preset speed

### Advantages

✔ No protocol  
✔ No timeout  
✔ Works on all models  
✔ Extremely reliable  

### Limitation

- Only 4 speeds

---

# 🔥 4. Heaters

- Dry contact only
- "Fireman switch"

👉 Control via relay

✔ No RS485 protocol

---

# 🧠 5. OmniLogic (Advanced Systems)

## Internal Bus

- RS485
- **38400 baud**
- Different protocol:

02 LEN ADDR CMD DATA... CRC_LO CRC_HI


- Real CRC16 (Modbus-style)
- Poorly documented

---

## Recommendation

❌ Do NOT reverse engineer RS485  
✔ Use:

- Local API (TCP XML)
- Cloud API

---

# ⚙️ Implementation Tips

## ✔ 1. Handle Multiple Baud Rates

| System | Baud |
|-------|------|
| AquaLogic | 19200 |
| AquaRite | 9600 |
| OmniLogic | 38400 |

---

## ✔ 2. Byte Stuffing Differences

| Protocol | Behavior |
|----------|---------|
| AQL | `0x10 → 0x10 0x10` |
| AquaRite | No stuffing |

---

## ✔ 3. Keypad Emulation Strategy

- Most robust control method
- Works across firmware versions

---

## ✔ 4. AquaRite Monitoring

- Best ROI feature
- Minimal code (~50 lines)

---

## ✔ 5. Pump Control Strategy

| Method | Recommendation |
|--------|---------------|
| RS485 | Advanced use |
| Digital inputs | ✅ Preferred |

---

## ✔ 6. Isolation Required

⚠️ Hayward grounding is messy

Use:
- ADM2582E (isolated RS485)
- TVS protection

---

# ⚠️ Common Pitfalls

| Issue | Cause |
|------|------|
| Wrong baud | Mixed systems |
| Parser failure | Wrong stuffing |
| Pump timeout | No polling |
| No control | Using wrong bus |

---

# 📚 References

- `swilson/aqualogic` (Python)
- `ggreer/aqualogic` (Go)
- AquaRite Arduino/ESP projects
- `djbanjo/omnilogic`
- Home Assistant integrations

---

# 🧠 Vendor Comparison

| Feature | Jandy | Pentair | Hayward |
|--------|------|---------|--------|
| Documentation | Good | Excellent | Patchy |
| Protocol count | 1–2 | 2 | 3+ |
| Monitoring | LCD sniff | Broadcast | AquaRite bus |
| Pump control | RS485 | RS485 | Digital inputs |
| Heater control | Relay | Relay | Relay |

---

# 🚀 Recommended Architecture

For multi-vendor support:

- Separate parser per protocol:
  - AQL
  - A5 (Pentair)
  - DLE (shared variants)
- Use relays for:
  - Heaters
  - Fallback pump control
- Prefer **listen-only mode** when possible
- Use **separate UART per vendor**

---

# 🧠 Final Notes

- Hayward = flexibility at cost of complexity
- AquaLogic = easiest full-system integration
- AquaRite = easiest single-device integration
- OmniLogic = avoid RS485, use API

---