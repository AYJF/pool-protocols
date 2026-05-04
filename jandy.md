# Jandy AquaLink RS485 Protocol (Reverse-Engineered Overview)

This document summarizes practical details of the proprietary Jandy AquaLink RS485 protocol.  
While undocumented by Jandy/Zodiac, it has been reverse-engineered by the community  
(e.g. `aqualinkd`, `jandy-rs`, etc.).

---

## Physical Layer

- RS485, half-duplex, 2-wire (A/B) + GND  
- 9600 baud, 8N1, no flow control  
- Termination: 120Ω at bus ends  
- Cable:
  - Red/Black → 12–15V DC (power for panels)
  - Yellow/Green → RS485 A/B 

- Master (AquaLink RS panel) polls; everything else is a slave that only talks
  when addressed. If you build a controller you are effectively impersonating  
  the master, so make sure no real RS panel is on the bus or you'll collide. 

### Important Notes

- Master (AquaLink RS panel) polls all devices  
- Slaves only respond when addressed  
- If you implement a controller, you are the **master**
- Do **not** have two masters on the bus (collisions will occur)

---

## Frame Format (Classic Protocol)

Frames are delimited using DLE/STX/ETX:
0x10 0x02 DEST CMD [ARGS...] CHKSUM 0x10 0x03
DLE STX DLE ETX

### Fields

- **DEST** — destination address (1 byte)
- **CMD** — command byte
- **ARGS** — 0..N data bytes
- **CHKSUM** — 8-bit sum of bytes from first `0x10` to last argument (mod 256)

### Byte Stuffing

- Any literal `0x10` in payload must be encoded as:

0x10 0x00

- Required to avoid confusion with framing bytes

---

## Device Address Map

| Device Class            | Address Range |
|------------------------|--------------|
| Master / Panel         | `0x00`       |
| Wired RS Keypad        | `0x09–0x0B`  |
| OneTouch Keypad        | `0x40–0x43`  |
| iAqualink              | `0x20–0x23`  |
| PDA Remote             | `0x60–0x63`  |
| SWG / AquaPure         | `0x50–0x53`  |
| VSP / ePump            | `0x78–0x7B`  |
| JXi Heater             | `0x68–0x6B`  |
| Chemlink / TruSense    | `0x30–0x33`  |

---

## Command Set (Classic Panel ↔ Keypad)

The panel polls devices every ~50 ms.

| CMD  | Description |
|------|------------|
| `0x00` | Probe ("are you there?") |
| `0x01` | ACK (with status data) |
| `0x02` | Status message (ASCII display text) |
| `0x03` | LED state bitmap |
| `0x05` | Clock/date |
| `0x06` | Pump status |
| `0x0B` | Long message |

### Example Exchange

TX: 10 02 0A 00 1C 10 03 ; probe
RX: 10 02 00 01 00 00 13 10 03 ; ack
TX: 10 02 0A 03 00 00 00 00 1F 10 03 ; LED state
TX: 10 02 0A 02 'P' 'O' 'O' 'L' ... CK 10 03


---

## Variable Speed Pumps (VSP / ePump)

Uses extended frame format:

0x10 0x02 0x78 CMD LEN DATA... CHKSUM 0x10 0x03


### Commands

| CMD  | Description |
|------|------------|
| `0x40` | Take remote control |
| `0x41` | Release control |
| `0x43` | Set ON/OFF |
| `0x44` | Set RPM (uint16 BE) |
| `0x45` | Set flow (GPM) |
| `0x46` | Request status |

### Behavior Notes

- Must poll ≥ 1 Hz or control times out
- Pump enforces RPM ramp internally
- Priming mode ignores RPM commands

---

## Salt Chlorinator (SWG / AquaPure)

- Address: `0x50`
- Simple protocol

### Response Fields

- Bits 0–3: fault / salt status
- Bit 4: polarity
- Byte 2: salinity (PPM / 50)

---

## Heater Integration

### Case 1: Legacy Heaters

- Not RS485
- Controlled via relay ("fireman switch")
- Simplest integration

### Case 2: JXi / IQ Heaters

- Address: `0x68`
- Uses extended protocol

Supports:
- Enable/disable
- Setpoint
- Mode (pool/spa)
- Status + fault reporting

---

## Implementation Tips

### 1. Passive Sniff First

- Capture real traffic before implementing
- Use USB-RS485 adapter or logic analyzer

---

### 2. Choose Role

- If panel exists → act as **slave (keypad/PDA)**
- If no panel → act as **master**

---

### 3. Timing

- Poll interval: ~50–100 ms
- Response window: ~20 ms
- Use hardware-driven DE/RE switching

---

### 4. Frame Detection

- Use UART idle detection  
**OR**
- Detect `0x10 0x03` and validate checksum

---

### 5. Checksum Rules

- Include `0x10 0x02`
- Exclude stuffed `0x00` bytes
- Sum original unescaped data

---

### 6. Reference Implementations

- `sfeakes/aqualinkd` (most complete)
- `russhome/AqualinkAutomate`
- Older aqualink-emu projects

---

## Safety & Practical Considerations

### ⚠️ Legal

- Protocol is proprietary
- Reverse engineering OK for personal use
- Commercial use → consult legal advice

---

### ⚡ Power

- Bus carries 12–15V
- Fuse your tap point

---

### ⚠️ Grounding

- Multiple earth references common
- Use **isolated RS485 transceivers**
  - Example: ADM2582E

---

## Summary

- RS485 master/slave polling system
- DLE/STX/ETX framed protocol
- Mix of classic and extended frames
- Timing and bus discipline are critical
- Reverse-engineered, not officially documented

---


                                                                                
  Implementation tips for an embedded build
                                                                                
  A few things that will save you days:
                                                                                
  1. Listen first, talk second. Spend a session just dumping the bus between a  
  real AquaLink panel and the equipment you want to drive. The protocol has many
   model-specific quirks (a SWG firmware rev will respond differently than      
  another). A $10 USB-RS485 dongle + socat or any logic analyzer is enough.

  2. Don't be both master and slave at once. Pick a role. If a Jandy RS panel
  exists on the bus, impersonate a keypad address (e.g. 0x40 OneTouch slot, or  
  an unused PDA slot at 0x60). If there's no panel, you become the master and
  poll everything yourself.    

  3. Timing matters. Master polls at ~50–100 ms cadence. Slaves must reply
  within ~20 ms or the master assumes the slot is empty. On an MCU, drive the   
  RS485 DE/RE pin from a hardware timer or DMA-completion interrupt, not from a
  main loop — bit-banging the turnaround will cause dropped replies.  

  4. UART idle line detect is your friend for framing. Or, just hunt for 10 03
  and then validate the checksum backwards.    

  5. Checksum bug to watch for: include the 0x10 0x02 start bytes in the sum,
  and do not include any escaped 0x00 stuffing bytes — sum the original         
  unstuffed payload.

  6. Reference implementations worth reading:                                   
    - aqualinkd (Github: sfeakes/aqualinkd) — most actively maintained, written 
  in C, runs on a Pi, has the cleanest protocol decoder                         
    - russhome/AqualinkAutomate and the older aqualink-emu projects — useful for
   cross-checking byte semantics                                                
    - The "Jandy iAquaLink" wiki pages on the aqualinkd repo are the closest
  thing to a spec sheet that exists.                                            
                  
  Things to be careful about                                                    
                  
  - Legal/IP: Jandy/Zodiac does not publish this protocol. Reimplementing it for
   personal/interop use is generally fine in the US (interop reverse
  engineering), but don't ship a commercial product without talking to a lawyer.
  - Bus power: the red AquaLink cable carries 12–15 VDC for the panels. If you
  tap into that for your controller, fuse it; a shorted RS485 line on a wet pool
   deck will happily melt things.
  - Ground loops: heater/pump/SWG often each have their own earth. Use an       
  isolated RS485 transceiver (ADM2582E or similar) — it's worth the few extra   
  dollars.
                                                                                