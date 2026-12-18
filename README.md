<p align="center">
  <img src="resources/com/digitalignite/modbuslens/res/logo_720.png" alt="DIGITAL IGNITE" width="320">
</p>

<h1 align="center">ModbusLens</h1>

<p align="center">
  <b>Modbus TCP client, frame analyser, scanner and simulator for Windows</b><br>
  A free tool by <a href="https://www.di-morocco.com">DIGITAL IGNITE</a>
</p>

---

## About

**ModbusLens** is a **free tool developed by DIGITAL IGNITE to help engineers test industrial protocols**, in
this case **Modbus TCP**.

It sends every public Modbus function, explains every frame **byte by byte**, finds devices and their register
maps on the network, and includes a Modbus TCP slave simulator for training and testing. It is meant for
automation and instrumentation engineers, commissioning teams, trainers and OT security assessors.

![Client](docs/client-values.png)

## Features

### Modbus TCP client (master)
- **Every public function code:**

  | FC | Function | FC | Function |
  |---|---|---|---|
  | 01 | Read Coils | 15 | Write Multiple Coils |
  | 02 | Read Discrete Inputs | 16 | Write Multiple Registers |
  | 03 | Read Holding Registers | 17 | Report Server ID |
  | 04 | Read Input Registers | 20 | Read File Record |
  | 05 | Write Single Coil | 21 | Write File Record |
  | 06 | Write Single Register | 22 | Mask Write Register |
  | 07 | Read Exception Status | 23 | Read/Write Multiple Registers |
  | 08 | Diagnostics (all sub-functions) | 24 | Read FIFO Queue |
  | 11 | Get Comm Event Counter | 43/14 | Read Device Identification |
  | 12 | Get Comm Event Log | 43/13 | CANopen General Reference |

- **Custom / raw PDU** for user-defined function codes (65-72, 100-110) and deliberately malformed tests
- A live preview of the exact frame before it is sent
- Polling at a chosen interval
- Each address also shown in 1-based notation (e.g. PDU address 0 = 40001)
- Values decoded as UINT16, INT16, hex, binary, ASCII, **Float32, INT32, UINT32** in the four word orders
  (ABCD, CDAB, BADC, DCBA)
- Transaction log with round-trip time and CSV export

### Frame analysis and explanation
- Every request and response explained **field by field**: MBAP header, function code, addresses, quantities,
  byte counts, values and exception codes
- Bytes colour-coded by field, with a tooltip on each byte
- Checks against the specification: wrong lengths, byte counts, quantity limits, coil values, non-echoed writes
- Each exception code explained with its likely cause

![Frame analysis](docs/frame-analysis.png)

### Discovery
- **Network scan** of TCP 502 (ranges like `10.0.0.1-254` or `10.0.0.0/24`), with optional device identification
- **Unit ID scan** behind Modbus gateways (1-247)
- **Device identification** (FC43/14 basic, regular and extended)
- **Register map probe** of the four data tables, read-only, with exact readable ranges and CSV export

![Register map](docs/register-map.png)

### Slave simulator
- Modbus TCP server implementing every function above
- Editable coils, discrete inputs, input and holding registers, and device identification
- Mapped-size limit (exception 02 beyond it), unit ID filter, **forced exceptions**, response delay
- Animated values (sine, ramp, float) for live polling demos
- Decoded log of every frame received and sent

![Simulator](docs/simulator.png)

### Frame decoder
- Paste any **Modbus TCP** or **Modbus RTU** frame and get the full explanation (the RTU CRC is checked)

> ⚠️ **Use with care:** write functions (05, 06, 15, 16, 21, 22, 23 and raw PDUs) are sent directly to the
> device you target and can change real outputs and set-points. Check the IP address, unit ID and address
> before sending, and use the built-in simulator for training.

## Installation

1. Download the latest `ModbusLens-x.y.z.msi` from the [Releases](../../releases) page.
2. Run the installer (Next → Next → Install). Administrator rights are needed to install into *Program Files*.
3. Start **ModbusLens** from the Start menu (group *DIGITAL IGNITE*) or the desktop shortcut.

**Requirements:** Windows 10 or 11, 64-bit. The Java runtime is included in the installer.

## Quick start

1. **Simulator** page: click **Start server**. Port 502 is the default; use another port such as 5020 if 502 is
   already taken.
2. **Client** page: enter `127.0.0.1`, the same port and unit ID 1, then click **Connect**.
3. Choose *FC03 Read Holding Registers* and click **Send request**.
4. Open the **Frame analysis** tab to see each byte explained.

## About DIGITAL IGNITE

DIGITAL IGNITE builds software for industrial and power-utility environments: OT/ICS cybersecurity, substation
automation and energy tools. ModbusLens is part of a family of free tools for testing industrial protocols,
alongside **IEC850Lens** (IEC 61850) and **IEC104Lens** (IEC 60870-5-104).

| | |
|---|---|
| 🌐 Website | [www.di-morocco.com](https://www.di-morocco.com) |
| ✉️ Email | [contact@di-morocco.com](mailto:contact@di-morocco.com) |
| 💼 LinkedIn | [linkedin.com/company/digitignite](https://www.linkedin.com/company/digitignite/) |
| ▶️ YouTube | [@DIGITALIGNITE-MA](https://www.youtube.com/@DIGITALIGNITE-MA) |

---

<p align="center">© 2026 DIGITAL IGNITE. All rights reserved.</p>
