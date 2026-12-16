# Software Stack for Timepix3/GridPix at IAPS

Overview of all software, repositories and dependencies used to run the GridPix detector experiment.

---

## 1. Timepix3 Data Acquisition (tpx3-daq)

DAQ software for Timepix3 developed by University of Bonn. The tpx3_gui in this software is our only interface to communicate with Timepix3.

| Item | Link |
|---|---|
| Repository | https://github.com/GasDet-Bonn/tpx3-daq |
| README / installation | https://tpx3-daq.readthedocs.io/en/latest/ |

### Online monitor

- The online monitor is **already included** in the `tpx3-daq` repository, so no separate install is needed.
- The generic online monitor it is based on: https://github.com/SiLab-Bonn/online_monitor

---

## 2. FPGA Firmware
- There are two FPGA readout systems the MIMAS A7 with Artix7 and SRS FECv6 with the Virtex 6. With the W30-F11 chip we currently use with the IAPS Gridpix, only the SRS FECv6 firmware exists. MIMAS A7 is not usable with it.
- Firmware images are **normally supplied by Bonn**, ready to use:
  - `.bit` — bitstream, for direct (volatile) programming of the FPGA over JTAG
  - `.mcs` — PROM/flash file, for writing to the on-board SPI flash so the firmware loads at power-up, again over JTAG
- To compile the firmware yourself (Virtex6), confirm with Bonn (Markus) the pin maps
  - the source is here: https://github.com/GasDet-Bonn/tpx3-daq/tree/master/firmware/src
  - dependecies : https://github.com/silab-Bonn/basil
  - more depedencies : **there is one more dependency, I will update it when I rememember :(**



### Flashing the FPGA

- Tool: **Xilinx ISE 14.7** (iMPACT), run through the official **VirtualBox VM** ("ISE Design Suite for Windows 10 and Windows 11 – 14.7")
- Download (AMD account required): https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/legacy-ise/14_7-windows.html
- Pass the USB JTAG programmer (in lab) through to the VM .

---

## 3. Gas Flow Control — Bronkhorst

- Software: **Bronkhorst FlowSuite** (installed from the Microsoft Store)
- Product page: https://www.bronkhorst.com/products/software/bronkhorst-flowsuite/
- FlowSuite supports **scripting natively in its UI**, so no external tools are needed for automated flow sequences.

---

## 4. High Voltage — CAEN HV Module SY5527LC/A1526

- GUI: **CAEN GECO2020**
  - Download: https://www.caen.it/products/GECO2020
  - Log in to the CAEN website with an **@inaf.it email address** to download.
- Python control: the module accepts Python interface commands.
  - Install the **CAEN HV Wrapper Library** from https://caen.it/products/caen-hv-wrapper-library/
  - Install the python binding from https://github.com/caenspa/py-caen-libs/tree/main
  - Example script to send and recieve commands from the HV unit are present in https://github.com/caenspa/py-caen-libs/tree/main/examples

---

## 5. Other Systems (Contact Persons)

| System | Software | Contact |
|---|---|---|
| Grid oscilloscope | Oscilloscope Control/DAQ software | **Matteo** |
| Amptek PX4 | Silicon detector Control/DAQ software | **Fabio** |
| XPS | Translation/Rotary Stages | **Fabio** |

---

## Quick Reference

| Purpose | Software | OS / Platform | Source |
|---|---|---|---|
| Timepix3 DAQ + online monitor | tpx3-daq | Linux (Python) | GitHub |
| FPGA firmware | `.bit` / `.mcs` | — | Bonn (or compile from source) |
| FPGA flashing | Xilinx ISE 14.7 (iMPACT) | VirtualBox VM | AMD |
| Gas flow | Bronkhorst FlowSuite | Windows | Microsoft Store |
| Caen SY5527LC HV | CAEN GECO2020 + Library | Windows / Linux | caen.it, GitHub |
| Digital oscilloscope | ? | Windows | Matteo |
| Amptek | Legacy software | Windows | Fabio |