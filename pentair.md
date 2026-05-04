# Pentair RS485 Protocol (Reverse-Engineered Overview)

Pentair's RS485 protocol is significantly better documented than Jandy’s, largely thanks to community projects like:

- `nodejs-poolController` (tagyoureit / njsPC)
- `Pentair-Pool-Controller-Pi`
- `pyPentair`, `pentair-pool`

⚠️ Important: There are **two distinct protocols on the same RS485 bus**.

---

## 🔌 Physical Layer

- RS485, half-duplex, 2-wire + GND  
- 9600 baud, 8N1  
- 4-pin terminal:
  - `+` (optional 12V)
  - `GND`
  - `A`
  - `B`
- 120Ω termination recommended (especially for long runs)
- Use **isolated RS485 transceiver** (noise from pumps/heaters)

---

## 🧠 Two Protocols on the Bus

| Protocol                | Devices Used By                                  | Frame Type |
|------------------------|--------------------------------------------------|-----------|
| IntelliComm (0xA5)     | Panels, pumps, heaters, valves, IntelliChem      | `FF 00 FF A5 ...` |
| IntelliChlor (DLE/STX) | Salt cell only                                   | `10 02 ... 10 03` |

👉 Your parser must detect both.

---

# 📡 Protocol 1: IntelliComm (0xA5)

## Frame Format
FF 00 FF A5 VER DST SRC CMD LEN [DATA...] CHK_HI CHK_LO


### Fields

- **Preamble**: `FF 00 FF` (ignore extra FFs)
- **Start**: `A5`
- **VER**:
  - `0x00` = IntelliTouch / EasyTouch
  - `0x01` = IntelliCenter
- **DST / SRC**: addresses
- **CMD**: command
- **LEN**: payload length
- **CHK**: 16-bit sum (big-endian)

### Checksum

- Sum from `A5` → last data byte
- Do NOT include `FF 00 FF`
- No CRC

---

## 🧾 Address Map

| Range      | Device Class |
|------------|-------------|
| `0x0F`     | Broadcast |
| `0x10`     | Main panel |
| `0x20–2F`  | Remote panels |
| `0x30–3F`  | Wireless remotes |
| `0x40–4F`  | Pumps (varies) |
| `0x50–5F`  | Heaters |
| `0x60–6F`  | Pumps (real-world usage) |
| `0x70–7F`  | Chlorinators |
| `0x80–8F`  | Valves |
| `0x90–9F`  | Heat pumps |

⚠️ Pump addresses commonly: `0x60–0x63`

---

## 🔧 Pump Control (IntelliFlo)

### Common Commands

| CMD | Description |
|-----|------------|
| `0x01` | Write register |
| `0x04` | Take/release control |
| `0x05` | Set time |
| `0x06` | Run/stop |
| `0x07` | Status request |
| `0xC4` | Run program |

---

### Set RPM Example

A5 00 60 10 01 04 02 C4 [RPM_HI] [RPM_LO] CHK


---

### Pump Status Response (CMD 0x07)

| Byte | Meaning |
|------|--------|
| 0    | Run state |
| 1    | Mode |
| 2    | Drive state |
| 3–4  | Watts |
| 5–6  | RPM |
| 7    | GPM |
| 8    | Load (%) |
| 9    | Error |
| 10   | Timer |
| 11–14| Clock |

---

### Important Behavior

- Must poll ≥ 1 Hz
- Send `0x04 [0xFF]` to take control
- Pump reverts if polling stops

---

## 🏠 Main Panel (DST = 0x10)

### Common Commands

| CMD  | Description |
|------|------------|
| `0x02` | Status broadcast |
| `0x05` | Time |
| `0x08` | Heat status |
| `0x10` | Custom names |
| `0x11` | Schedule read |
| `0x86` | Set circuit |
| `0x88` | Set heat |
| `0x96` | Set schedule |
| `0xD8` | Light control |

---

### Status Broadcast

- Sent every ~1–2 seconds
- Contains:
  - Temps
  - Circuits
  - Valves
  - Modes

👉 You can build a **read-only monitor with zero TX**

---

## 🔥 Heater (DST = 0x50)

- `0x08` → read status
- `0x88` → set mode/setpoint

⚠️ Many heaters still use relay control instead

---

# 📡 Protocol 2: IntelliChlor (Salt Cell)

## Frame Format
10 02 DST CMD DATA... CHK 10 03


### Notes

- Same as Jandy-style framing
- No byte stuffing (usually)
- 8-bit checksum

---

## Commands

| CMD | Description |
|-----|------------|
| `0x00` | Probe/version |
| `0x11` | Set output % |
| `0x12` | Status |
| `0x14` | Version |
| `0x20` | Extended status |

---

## Status Response

| Field | Meaning |
|------|--------|
| Byte 0 | Salt level (×50 ppm) |
| Byte 1 | Status flags |

### Flags

- bit0: low salt  
- bit1: very low salt  
- bit2: high salt  
- bit3: high current  
- bit4: clean cell  
- bit5: low voltage  
- bit6: low temp  

---

## Timing

- Poll every ~30 seconds
- Cell runs autonomously

---

# ⚙️ Implementation Tips

## ✔ 1. Passive Listening

- Decode `0x02` broadcasts
- No TX required for monitoring

---

## ✔ 2. Choose Your Role

| Mode | Description |
|------|------------|
| Replace panel | You are master |
| Augment panel | Risk conflicts |
| Direct-to-device | Best (isolated bus) |

---

## ✔ 3. Frame Detection

- Sync on `00 FF A5`
- Ignore idle `FF`

---

## ✔ 4. Checksum

```cpp
uint16_t sum = 0;
for (byte in frame)
    sum += byte;
```

# implementation tips
                     
  Pentair-specific things that will save you grief:
                                                                                
  1. Listen-only mode is incredibly productive. The IntelliTouch/IntelliCenter  
  panel broadcasts A5 .. 02 status packets every 1–2 seconds containing  
  virtually every interesting state value. If your goal is monitoring, you don't
   have to send anything — just decode the broadcasts. njsPC runs in this mode
  by default.
  2. Decide whether you're replacing or augmenting the panel. If a real
  IntelliCenter/IntelliTouch is on the bus, it will fight you for control of the
   pump. Pick your role:
    - Augment: impersonate a remote (0x20) and inject only commands the panel   
  doesn't issue, e.g. an unused circuit toggle. Risky — the panel will sometimes
   overwrite you.
    - Replace the panel entirely: don't connect any Pentair main panel to the   
  bus. You become master at 0x10.                                               
    - Talk directly to the pump on a separate bus: the cleanest option. Run a
  2-wire RS485 from your MCU into just the pump's COM port; no panel involved.  
  The pump only ever hears your commands and replies to you.
  3. The 16-bit checksum is just a sum, not a CRC. Don't overthink it: chk =    
  sum(bytes from A5 to last data); send chk>>8, chk&0xFF.                       
  4. Frame from 00 FF A5, not from FF. The bus has long idle stretches of 0xFF
  (RS485 idle high). Looking for the transition 00 FF A5 is far more reliable.  
  5. Pump RPM scheduling is internal. IntelliFlo can store 4 "external programs"
   (1–4) with RPM and duration. You can either (a) set each program's RPM via   
  the register-write CMD 0x01 and then CMD 0xC4 to run it, or (b) just hammer
  the live RPM register from your controller. (b) is simpler; (a) survives a    
  controller reboot more gracefully.
  6. Don't trust IntelliFlo's reported GPM unless a flow sensor is wired. With
  no sensor it returns 0 or a curve estimate that's wildly wrong at low RPM.    
  7. MasterTemp heaters have their own RS485 quirk: the heater's "remote"
  terminal block is a dry contact, not the comm bus. The bus port on the heater 
  is for diagnostics and only some firmware revs accept setpoint commands over
  it. Most installs drive the heater with a 24 V relay just like Jandy/Laars.   
  8. ScreenLogic protocol is a layer above this. ScreenLogic gateways (PL-P4,
  etc.) tunnel a JSON-ish API over WiFi/Ethernet to the panel, which then       
  translates to RS485. If you have a ScreenLogic gateway on the network, talking
   to it is much easier than RS485 — see node-screenlogic. Worth knowing as an  
  alternative if RS485 turns into a slog.