# ModbusLens

**Modbus TCP for Windows** · Free tool by [DIGITAL IGNITE](https://www.di-morocco.com)

Compare a Modbus register value with the bytes that represent it. ModbusLens combines a TCP client, a server simulator and a frame decoder so you can test a register map or demonstrate polling without a physical PLC.

[Download the latest Windows installer](../../releases/latest) · [All releases](../../releases) · [Quick start](#quick-start) · [Features](#features)

## Installation

**System requirements** — Windows 10 or 11 (64-bit).

1. Open the [latest release](../../releases/latest) and download the **ModbusLens** file ending in `.msi` under **Assets**.
2. Run the installer and follow the prompts.
3. Open **ModbusLens** from the Windows Start menu.

## Quick start

1. Open **Simulator** and click **Start server**. Use port `502` or choose `5020` if the default port is busy.
2. In **Client**, enter `127.0.0.1`, the same port and unit ID `1`. Click **Connect**.
3. Select **FC03 – Read Holding Registers** and click **Send request**.
4. In **Frame analysis**, compare the requested address and quantity with the byte count and values in the response.
5. Change a holding register in the simulator and repeat the read. Look for the bytes that changed.

**Working with equipment** — Write requests can change physical outputs and setpoints. Verify the connected device, unit ID, address and value before an authorized write.

## Features

| Tool | What you can check |
| --- | --- |
| **TCP client** | Preview requests, set the polling interval and review round-trip times in the transaction log. |
| **Frame analysis** | Hover over color-coded bytes to inspect the MBAP header, function code, addresses, quantities, values and exceptions. |
| **Frame decoder** | Paste a TCP or RTU frame for a field-by-field explanation. The decoder also checks the RTU frame CRC. |
| **Register map** | Review device identification, gateway unit IDs and readable ranges for coils, discrete inputs, input registers and holding registers. |
| **Simulator** | Edit values and device identification, generate changing signals, and simulate delayed responses and exceptions. |
| **CSV export** | Save the transaction log or register map for your test records. |

### Interpreting register values

- **Addressing** — The first holding register appears as protocol address `0` and reference `40001`.
- **16-bit values** — Compare signed and unsigned integers, hexadecimal, binary and ASCII.
- **32-bit values** — Interpret two registers as `Float32`, `INT32` or `UINT32`. Compare the byte arrangements `ABCD`, `CDAB`, `BADC` and `DCBA`.

### Frame checks

The analyzer checks lengths, byte counts, quantities, coil values and write confirmations. When a device returns an exception, the analyzer explains the code and its likely cause.

### Function codes

The client and simulator support the functions below. Codes are shown in decimal.

| Code | Function | Code | Function |
| --- | --- | --- | --- |
| 01 | Read Coils | 15 | Write Multiple Coils |
| 02 | Read Discrete Inputs | 16 | Write Multiple Registers |
| 03 | Read Holding Registers | 17 | Report Server ID |
| 04 | Read Input Registers | 20 | Read File Record |
| 05 | Write Single Coil | 21 | Write File Record |
| 06 | Write Single Register | 22 | Mask Write Register |
| 07 | Read Exception Status | 23 | Read/Write Multiple Registers |
| 08 | Diagnostics | 24 | Read FIFO Queue |
| 11 | Get Comm Event Counter | 43/14 | Read Device Identification |
| 12 | Get Comm Event Log | 43/13 | CANopen General Reference |

## About DIGITAL IGNITE

DIGITAL IGNITE develops software for substation automation, energy management and industrial cybersecurity.

Other free protocol tools from DIGITAL IGNITE include **IEC850Lens** (IEC 61850), **IEC104Lens** (IEC 60870-5-104), and **DNP3Lens** (DNP3).

[Website](https://www.di-morocco.com) · [contact@di-morocco.com](mailto:contact@di-morocco.com) · [LinkedIn](https://www.linkedin.com/company/digitignite/) · [YouTube](https://www.youtube.com/@DIGITALIGNITE-MA)

---

© 2026 DIGITAL IGNITE. All rights reserved.
