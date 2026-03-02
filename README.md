# Lab 5 — I2C Communication with PMOD_AD2 on PYNQ

## Overview

This lab explores I2C communication on the **PYNQ-Z2 FPGA board** using the **PMOD_AD2** peripheral, which is built around the **AD7991** — a 12-bit, 4-channel ADC from Analog Devices. The lab progresses through three levels of abstraction for reading ADC data:

1. **High-level PYNQ library** (`Pmod_ADC`) — minimal setup, handled entirely by PYNQ
2. **MicroblazeLibrary** — Python-driven I2C commands via RPC to the MicroBlaze processor
3. **Direct MicroBlaze** — native C code compiled and run on the MicroBlaze processor itself

---

## Hardware

- **Board:** PYNQ-Z2
- **Peripheral:** PMOD_AD2 (AD7991 ADC)
- **Interface:** I2C
- **ADC resolution:** 12-bit (values 0–4095)
- **Channels:** 4 (CH0–CH3)
- **I2C address:** `0x28`

---

## File

- `iic_example.ipynb` — Main Jupyter notebook covering all three approaches

---

## Approaches

### 1. PYNQ Pmod_ADC Library

The simplest approach. PYNQ's built-in library abstracts all I2C communication.

```python
from pynq.overlays.base import BaseOverlay
from pynq.lib import Pmod_ADC

base = BaseOverlay("base.bit")
adc = Pmod_ADC(base.PMODA)

adc.read_raw(ch1=1, ch2=0, ch3=0)  # raw 16-bit result
adc.read(ch1=1, ch2=0, ch3=0)      # voltage value
```

---

### 2. MicroblazeLibrary (Python I2C)

Goes one level deeper — uses Python to send raw I2C commands to the AD7991 via the MicroBlaze processor over an ARM↔MicroBlaze RPC interface.

```python
from pynq.lib import MicroblazeLibrary

liba = MicroblazeLibrary(base.PMODA, ['i2c'])
device = liba.i2c_open(...)

buf = bytearray(2)
buf[0] = int('00010000', 2)   # config byte — selects channel(s)
device.write(0x28, buf, 1)    # write config to ADC
device.read(0x28, buf, 2)     # read 2 bytes back (1 channel)

result_12bit = ((buf[0] & 0x0F) << 8) | buf[1]
```

---

### 3. Direct MicroBlaze (C)

The lowest-level approach. C code is compiled and runs natively on the MicroBlaze processor. Python calls the function once and receives the final result — no repeated ARM↔MicroBlaze round-trips per I2C operation.

```c
%%microblaze base.PMODA
#include "i2c.h"

int read_adc() {
    i2c device = i2c_open(3, 2);
    unsigned char buf[2];
    buf[0] = 0;
    i2c_write(device, 0x28, buf, 1);
    i2c_read(device, 0x28, buf, 2);
    return ((buf[0] & 0x0F) << 8) | buf[1];
}
```

```python
read_adc()  # call from Python
```

---

## Key Concepts

### AD7991 I2C Response Format

Each ADC conversion result is returned as a **2-byte (16-bit) word**:

```
Byte 0:  [ 0 | 0 | CH1 | CH0 | D11 | D10 | D9 | D8 ]
Byte 1:  [ D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 ]
```

- **Bits 7–6:** Always 0
- **Bits 5–4:** Channel address (which channel this result came from)
- **Bits 3–0 of byte 0 + all of byte 1:** 12-bit ADC result (`D11–D0`)

### Extracting the 12-bit Result

```c
return ((buf[0] & 0x0F) << 8) | buf[1];
```

| Step | Operation | Purpose |
|---|---|---|
| `buf[0] & 0x0F` | Mask upper 4 bits | Strip the 2 leading zeros and 2-bit channel address |
| `<< 8` | Shift left 8 bits | Place D11–D8 in the correct position |
| `\| buf[1]` | OR with lower byte | Combine with D7–D0 |

The result is the **12-bit ADC reading** in the range 0–4095.

---

### Selecting Channels via the Config Byte

The AD7991 configuration register uses bits 7–4 to enable channels. Set a bit to `1` to include that channel in the conversion cycle:

```
buf[0]: [ CH3 | CH2 | CH1 | CH0 | x | x | x | x ]
          bit7   bit6   bit5   bit4
```

| Config byte | Channels enabled | Bytes to read |
|---|---|---|
| `00010000` | CH0 only | 2 |
| `00100000` | CH1 only | 2 |
| `00110000` | CH0 + CH1 | 4 |
| `01010000` | CH0 + CH2 | 4 |
| `11110000` | All 4 channels | 8 |

**Important:** Reading multiple channels requires scaling the buffer and read size — each enabled channel produces **2 bytes**:

```python
buf = bytearray(4)                    # 2 channels x 2 bytes
buf[0] = int('00110000', 2)           # enable CH0 + CH1
device.write(0x28, buf, 1)
device.read(0x28, buf, 4)             # read 4 bytes

ch_a = ((buf[0] & 0x0F) << 8) | buf[1]   # first result
ch_b = ((buf[2] & 0x0F) << 8) | buf[3]   # second result

# Identify which channel each result belongs to
ch_a_id = (buf[0] & 0x30) >> 4
ch_b_id = (buf[2] & 0x30) >> 4
```

---

### MicroblazeLibrary vs. Direct MicroBlaze

| | MicroblazeLibrary | Direct MicroBlaze |
|---|---|---|
| **Language** | Python | C |
| **Where code runs** | ARM CPU (RPC to MicroBlaze) | MicroBlaze processor directly |
| **I2C overhead** | ARM↔MicroBlaze round-trip per call | All I2C ops local to MicroBlaze |
| **Flexibility** | Limited to pre-built library functions | Full C — loops, timing, custom logic |
| **Buffer location** | Python `bytearray` on ARM | `unsigned char[]` on MicroBlaze |
| **Best for** | Interactive prototyping/debugging | Performance-sensitive or complex logic |

With **MicroblazeLibrary**, every `device.write()` / `device.read()` is a remote procedure call — Python marshals the command over shared memory to the MicroBlaze and waits for it to execute. With **direct MicroBlaze**, Python calls the C function once and all I2C transactions happen natively on the MicroBlaze with no repeated round-trips.

---

## References

- [AD7991 Datasheet — Analog Devices](https://www.analog.com/media/en/technical-documentation/data-sheets/AD7991_7995_7999.pdf)
- [PYNQ Pmod Library Docs](https://pynq.readthedocs.io/en/v2.1/pynq_package/pynq.lib/pynq.lib.pmod.html#pynq-lib-pmod)
