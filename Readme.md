# Renesas RA Family IEC 60730/60335 ClassB Self Test SW Implementation

Resource: [RA Family IEC 60730/60335 Self Test Library for RA MCU](https://www.renesas.com/us/en/document/apn/ra-family-iec-6073060335-self-test-library-ra-mcu-cm4cm23)

Sample Code: [RA Family Self Test Sample code and Library](https://www.renesas.com/us/en/document/scd/ra-family-iec-6073060335-self-test-library-ra-mcu-cm4cm23?language=en)

Class B: Control functions, which are intended to prevent unsafe operation of the controlled
equipment. Examples: Thermal cut-offs and door locks for laundry equipment. IEC 60730 /
60335 Self Test Library provides to implement ClassB controls to any embedded SW.

## Environment
- E2 Studio version: **21.10.0**
- E2 Studio IDE is based on Eclipse Platform **4.20** (2021-06) and CDT version **10.3.1**.
- Toolchain: **GCC ARM Embedded**

### Board Support Package Configurations
- FSP Version: **v.3.3.0**
- Board: **Custom User Board (Any Device)**
- Device: **R7FA2E1A72DFL**
- RTOS: **No RTOS**

## Implementation

- Create a folder with the name `ClassB` in the project → `src` directory
- Add all `IEC Selftest` library folders into the ClassB folder

<img style="display:block; margin-left:auto; margin-right:auto;" src="./assets/images/classb_folders.PNG" alt="ClassB Folder Structure" width="300"/>



---

<p align="center"><strong>Author:</strong> Atalay PABUŞÇU</p>