# NFC Reader Selection for the Smart Wound Bandage

**Date:** 20 October 2026

**Stage:** Hardware selection and test planning

## Project aim

The aim of this project is to develop an NFC-based smart bandage for wireless temperature and strain sensing. The present work covers the antenna model, reader selection and the sensor-tag interface.

For the next hardware stage, I am evaluating the **STEVAL-25R200SA** reader kit with the **RF430FRL152HEVM** sensor tag. The first goal is reliable communication with the tag. Temperature acquisition, an external strain interface and operation using harvested RF power will be tested in stages.

## Reason for considering the ST reader

The earlier reader option was the **DLP-7970ABP**. Its availability is a concern, so the ST kit provides another route for development while keeping the original TI reader option open.

The STEVAL-25R200SA contains an **ST25R200 NFC reader**, an **STM32G0 controller** and antenna options, with an STLINK companion board. This means a separate MSP-EXP430G2 LaunchPad is not needed to control the ST reader. The RF430 tag still contains its own MSP430 processor; programming or debugging the tag is a separate requirement. [1, 4, 5]

## Proposed arrangement

```mermaid
flowchart TB
    PC["Windows PC: reader control and data logging"]
    READER["STEVAL-25R200SA reader kit"]
    TAG["RF430FRL152HEVM sensor tag"]
    TEMP["Onboard thermistor: initial temperature tests"]
    STRAIN["External strain interface: to be developed"]
    PC <-->|"USB / UART"| READER
    READER <-->|"13.56 MHz, ISO/IEC 15693"| TAG
    TAG --- TEMP
    STRAIN -.-> TAG
```

The RF430 evaluation board includes a thermistor and a light sensor for initial experiments. Strain sensing needs an external sensor circuit, an acquisition method and calibration. [4]

## Hardware and software

| Item | Use in the project |
| --- | --- |
| STEVAL-25R200SA | External NFC reader and its controller. |
| RF430FRL152HEVM | Sensor-tag platform for communication and acquisition tests. |
| STSW-ST25R019 | Windows GUI for initial reader evaluation. |
| STSW-ST25R020 | Reader firmware, RFAL and UART examples for later software integration. |
| External strain sensor and interface | Planned strain-measurement circuit. |
| PC logging application | Planned display and CSV export after sensor readings are verified. |

The ST kit documentation lists a 20 × 20 mm PCB antenna and alternative antenna arrangements. The exact kit contents and antenna choice will be checked before procurement. [1–3]

## Compatibility checks

The reader and tag both support **ISO/IEC 15693** at 13.56 MHz. The ST software also refers to this protocol as **NFC-V**. This makes the combination a candidate for testing, but successful sensor access still depends on the tag firmware, memory layout and commands used. [1, 2, 4]

I will check the following in order:

1. **Tag detection:** obtain a repeatable inventory response and UID from the RF430 board.
2. **Memory access:** read known blocks and compare the bytes with the applicable TI memory map and firmware documentation.
3. **Sensor configuration:** establish how measurements are enabled, scheduled and stored.
4. **Data conversion:** convert raw temperature readings using the documented format and calibration, then compare with a reference.
5. **Power:** verify that the reader field can support the required tag measurements without external tag power.

The ST GUI will be used for initial reader checks. The original TI GUI is a separate workflow; using the ST reader may require adapting the host-side commands and sensor decoding. Reading a tag or memory block alone does not confirm that a fresh sensor measurement has been acquired.

## Hardware test plan

### 1. Check the reader kit

Record the kit revision, GUI version and firmware version. Connect the reader using the supported USB arrangement and test a supplied demonstration tag. This establishes a reader baseline before introducing the RF430 board. [1–3]

### 2. Check RF430 communication

Configure the RF430 board according to its user guide, starting with a documented power arrangement. Run ISO/IEC 15693 inventory, record the UID and repeat the check at a fixed antenna position. [4, 5]

### 3. Read known memory locations

Use the documentation for the installed RF430 firmware to identify the block layout and expected contents. Save the command and response bytes. Confirm read access before changing tag configuration.

### 4. Acquire temperature and strain

Start with the onboard temperature channel. Record raw data, conversion formulas and reference measurements. Develop the external strain interface separately, including its excitation, acquisition and calibration. Each logged value should identify failed or stale readings.

### 5. Test RF-powered operation

Follow the TI guide when selecting the tag's power source. Remove external tag power for the RF-only test and check that sensor transactions remain repeatable. Record antenna alignment, separation, reader antenna and sensor configuration. [4, 5]

### 6. Add monitoring and CSV export

Once communication and conversion are repeatable, develop the PC interface for display and logging. The CSV should retain timestamps, raw readings, converted values and transaction status so that problems can be traced later.

## Current progress

| Task | Status |
| --- | --- |
| Reader alternative and software identified | Documented |
| ST reader and RF430 bench communication | Pending |
| Temperature acquisition and calibration | Pending |
| External strain interface and calibration | Pending |
| RF-powered measurements and reading distance | Pending |
| Monitoring application and CSV logging | Planned |

The next hardware milestone is a repeatable RF430 inventory response followed by a verified memory read. Reading distance and sensor performance will be recorded from the actual setup.

## Connection with the openEMS model

The antenna simulation targets the region around **13.56 MHz**. Its impedance, tuning and coupling must eventually be checked against the actual tag input, antenna layout and measurement arrangement. The simulation's **50 Ω reference** is used for port analysis; it is different from the RF430 tag input impedance.

Reader selection and coil validation remain separate tasks. Final S11 and impedance results require a stable simulation and convergence checks. The hardware reader tests will later provide measurements for comparison with the model.

## References

1. [STMicroelectronics — STEVAL-25R200SA](https://www.st.com/en/evaluation-tools/steval-25r200sa.html)
2. [STMicroelectronics — STSW-ST25R019 evaluation GUI](https://www.st.com/en/embedded-software/stsw-st25r019.html)
3. [STMicroelectronics — STSW-ST25R020 firmware](https://www.st.com/en/embedded-software/stsw-st25r020.html)
4. [Texas Instruments — RF430FRL152HEVM](https://www.ti.com/tool/RF430FRL152HEVM)
5. [Texas Instruments — RF430FRL152HEVM User's Guide, SLAU607](https://www.ti.com/lit/pdf/slau607)
