# PowerCommTools User Guide

**English** · [简体中文](https://github.com/tiredwind2945/PowerCommTools/wiki/Home-zh-CN) · [日本語](https://github.com/tiredwind2945/PowerCommTools/wiki/Home-ja) · [한국어](https://github.com/tiredwind2945/PowerCommTools/wiki/Home-ko) · [Français](https://github.com/tiredwind2945/PowerCommTools/wiki/Home-fr) · [Project home](https://github.com/tiredwind2945/PowerCommTools/blob/main/README.md)

Choose a tool for the job, verify the expected outcome with samples or a local simulator, then move to an authorized test environment.

![Workbench and six tools recorded in English interface mode](https://raw.githubusercontent.com/tiredwind2945/PowerCommTools/main/docs/images/demos/workbench-tour-en.gif)

## Tool directory

| Tool | What it does |
| --- | --- |
| [**PowerComm104**](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/iec104.md) | **IEC 60870-5-104 client and server simulator.** Run general interrogation; compare live indications and measurements against a point list; inspect raw APDUs, session events and offline snapshots. |
| [**PowerComm61850**](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/iec61850client.md) | **IEC 61850 MMS client and server simulator.** Load SCL, browse an IED, read MMS values and quality, and inspect report subscriptions. Start a simulator from an SCL model. |
| [**PowerCommModbus**](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/design/modbusguide.md) | **Modbus TCP master, RTU master and local TCP simulator.** Read registers, check address offsets, decode byte/word order and scaling, and inspect TX/RX. Try known values against the built-in loopback meter. |
| [**PowerComm103**](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/design/iec103master.md) | **IEC 60870-5-103 serial master and test relay.** Check serial link and polling, general interrogation, and timestamped SOE. Map CSV point names and trace an event back to an FT1.2 frame. |
| [**File Browser**](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/sclcomparison.md) | **Engineering models, drawings and recordings.** Browse SCL/CCD, RCD, CIM/E and point lists, compare SCL revisions, open SVG/DWG drawings, and inspect COMTRADE waveforms in tabs. |
| [**Network Diagnostics**](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/networktools.md) | **Connectivity and local network information.** Check Ping and TCP independently, choose a source address, inspect adapters, IPv4 routes and ARP, and export diagnostic evidence. |

## Start with a task

### Verify an IEC 104 point list and interrogation
Open the IEC 104 client or simulator. Use the [sample point list](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/examples/iec104points.csv) in an isolated test, check the addresses and interrogation completion, then compare values, quality, and logged frames. Save a communication snapshot or diagnostic bundle for handoff.
[Field checklist](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/iec104-field-checklist.md) · [Communication logs](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/logging.md)

### Check IEC 61850 data and reports
Load the [sample SCL model](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/examples/demostation.scd). Check object references and values from the MMS client, then inspect report control blocks, subscription state, and report entries. The server simulator can load an SCL model. A working MMS connection does not prove a report subscription is active.
[Client](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/iec61850client.md) · [Server simulator](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/iec61850server.md) · [Field checklist](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/iec61850-field-checklist.md)

### Check Modbus values on loopback
Start the built-in TCP meter simulator and use the master trial read. Check manual numbering versus wire offsets, then verify register count, value type, and byte/word order. The TCP simulator listens on loopback and is not an RTU slave.
[Modbus guide](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/design/modbusguide.md)

### Isolate an IEC 103 link, polling, or interrogation issue
Use the master and simulated relay with an isolated virtual serial pair or test bench. Check port open, link initialization, polling, and interrogation completion separately. Follow a timestamped event back to its frame, and use the CSV mapping for point names. The master sends queries: it is not a passive monitor and does not offer control, clock setting, or setting writes.
[IEC 103 test bench and diagnostics](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/design/iec103master.md)

### Inspect engineering files or diagnose connectivity
Keep a model, a second SCL revision, an [SVG single-line drawing](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/examples/demobay.svg), or a COMTRADE waveform in separate File Browser tabs. In Network Diagnostics, select the intended source address and record Ping, TCP, and route results independently. A TCP connection does not prove the application protocol handshake worked.
[SCL comparison](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/sclcomparison.md) · [Network diagnostics](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/networktools.md)

## Build, packaging, and verification scope

The suite uses Qt 6.10, Qt Quick/QML, C++17, CMake, and PowerCommFramework. The two Windows suite packagers require all six tools; custom source builds can select components. Linux recordings, loopback sessions, and virtual serial tests do not certify field devices or physical adapters.

[Architecture](https://github.com/tiredwind2945/PowerCommTools/blob/main/ARCHITECTURE.md) · [Build and release packaging](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/build.md) · [Documentation index](https://github.com/tiredwind2945/PowerCommTools/blob/main/docs/README.md)
