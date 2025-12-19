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

<p align="center">
<img src="./assets/images/classb_folders.PNG" alt="ClassB Folder Structure" width="300"/>
</p>

- ClassB → `generic` folder is for **Periodic** test callers and self-test available control
(`CLASSB_RUNTIME_PERIODIC_SELFTEST_AVAILABLE`)

- Exclude unnecessary source files (HW tests) from build dependencies if not used:
> “...\Project\src\ClassB\SelfTest\Tests\RAM_test\ramtest_march_HW.c”
> “...\Project\src\ClassB\SelfTest\Tests\RAM_test\ramtest_march_x_wom_HW.c”
> “...\Project\src\ClassB\SelfTest\Tests\RAM_test\ramtest_march_c_HW.c”
> “...\Project\src\ClassB\SelfTest\Tests\CPU_test\TestFPU”- *Exclude whole folder contents*

### Setting IWDT for ClassB
- IWDT must be configured for ClassB operation. Set the IWDT timeout period according to the ClassB test execution time.
- Open `configuration.xml` in order to change board-specific low-level implementations:

`configuration.xml` → `BSP` → **Properties** → `RA2E1 Family` → `OFS0 register setting` → **Independent WDT**.


- Add the **IWDT** (Independent Watchdog Timer) to `OFS0` registers with Autostart mode, **2048** cycles timeout period, **0%/100%** window positions, and `NMI request`.

<p align="center">
<img src="./assets/images/OFS_Watchdog_config.PNG" alt="ClassB Folder Structure" width="750"/>
</p>

- After IWDT initialization (generating code), `ra_cfg` → `fsp_cfg` → `bsp` → `bsp_mcu_family_cfg.h` file will change as below; (right: after init)


<p align="center">
<img src="./assets/images/OFS_Registers.PNG" alt="ClassB Folder Structure" width="750"/>
</p>

- The Independent Watchdog Timer should be initialized as soon as possible following a reset with a call to `IWDT_Init`:

```c
// Setup the Independent WDT
IWDT_Init();
```

- A watchdog timer refresh is called by calling this function in the ClassB periodic test caller function before and after executing the ClassB tests.

```c
// Regularly kick the watchdog to prevent it performing a reset.
IWDT_Kick();
```

### Setting Clock for ClassB

The monitoring of the main clock is set up with a single function call to `ClockMonitor_Init`. Clock configurations are shown below for an example project which use **RA2E1** MCU.


<p align="center">
<img src="./assets/images/Clock_Configuration.png" alt="ClassB Folder Structure" width="750"/>
</p>

The clock monitoring is then performed by hardware and so there is nothing that
needs to be done by software during the periodic tests. In order to enable interrupt
generation by the `CAC`, both Interrupt Controller Unit (`ICU`) and Nested Vectored Interrupt
Controller (`NVIC`) should be configured in order to handle it. In the interrupt controller unit
(`ICU`), set the event signal number corresponding to `CAC` frequency error interrupt and
CAC overflow in the `ICU` event link setting register (`IELSRn`). An example interrupt vector
table is shown below.

#### ra_gen/vector_data.h

```c
/* Vector table allocations */
#define VECTOR_NUMBER_SCI1_TXI ((IRQn_Type) 1) /* SCI1 TXI (Transmit
data empty) */
#define SCI1_TXI_IRQn
((IRQn_Type) 1) /* SCI1 TXI (Transmit
data empty) */
#define VECTOR_NUMBER_GPT5_COUNTER_OVERFLOW ((IRQn_Type) 2) /* GPT5
COUNTER OVERFLOW (Overflow) */
#define GPT5_COUNTER_OVERFLOW_IRQn
((IRQn_Type) 2) /* GPT5
COUNTER OVERFLOW (Overflow) */
#define VECTOR_NUMBER_SCI1_ERI ((IRQn_Type) 3) /* SCI1 ERI (Receive
error) */
#define SCI1_ERI_IRQn
((IRQn_Type) 3) /* SCI1 ERI (Receive
error) */
#define VECTOR_NUMBER_GPT0_COUNTER_OVERFLOW ((IRQn_Type) 4) /* GPT0
COUNTER OVERFLOW (Overflow) */
#define GPT0_COUNTER_OVERFLOW_IR
#define VECTOR_NUMBER_CTSU_WRITE ((IRQn_Type) 5) /* CTSU WRITE (Write
request interrupt) */
#define CTSU_WRITE_IRQn ((IRQn_Type) 5) /* CTSU WRITE (Write
request interrupt) */
#define VECTOR_NUMBER_GPT4_COUNTER_OVERFLOW ((IRQn_Type) 6) /* GPT4
COUNTER OVERFLOW (Overflow) */
#define GPT4_COUNTER_OVERFLOW_IRQn ((IRQn_Type) 6) /* GPT4
COUNTER OVERFLOW (Overflow) */
#define VECTOR_NUMBER_CTSU_END ((IRQn_Type) 7) /* CTSU END (Measurement
end interrupt) */
#define CTSU_END_IRQn ((IRQn_Type) 7) /* CTSU END (Measurement
end interrupt) */
#define VECTOR_NUMBER_SCI1_RXI ((IRQn_Type) 8) /* SCI1 RXI (Received
data full) */
#define SCI1_RXI_IRQn ((IRQn_Type) 8) /* SCI1 RXI (Received
data full) */
#define VECTOR_NUMBER_CAC_FREQUENCY_ERROR ((IRQn_Type) 9) /* CAC
FREQUENCY ERROR (Frequency error interrupt) */
#define CAC_FREQUENCY_ERROR_IRQn ((IRQn_Type) 9) /* CAC
FREQUENCY ERROR (Frequency error interrupt) */
#define VECTOR_NUMBER_SCI1_TEI ((IRQn_Type) 10) /* SCI1 TEI (Transmit
end) */
#define SCI1_TEI_IRQn ((IRQn_Type) 10) /* SCI1 TEI (Transmit
end) */
#define VECTOR_NUMBER_CAC_OVERFLOW ((IRQn_Type) 11) /* CAC OVERFLOW
(Overflow interrupt) */
#define CAC_OVERFLOW_IRQn ((IRQn_Type) 11) /* CAC OVERFLOW
(Overflow interrupt) */
#define VECTOR_NUMBER_CTSU_READ ((IRQn_Type) 14) /* CTSU READ
(Measurement data transfer request interrupt) */
#define CTSU_READ_IRQn ((IRQn_Type) 14) /* CTSU READ
(Measurement data transfer request interrupt) */
#endif /* VECTOR_DATA_H */
```

-  Create `CAC_FREQUENCY_ERROR` and `CAC_OVERFLOW` interrupts:
> Project → **configuration.xml** → Interrupts → `NewUserEvent`: <br>
> CAC → **CACFrequencyError** → Write ISR name `cac_ferrf_isr` <br>
> CAC → **CACOverflow** → Write ISR name `cac_ovff_isr` <br>


<p align="center">
<img src="./assets/images/User_Events.png" alt="ClassB Folder Structure" width="500"/>
</p>

- Create CRCCalculation output file
There is no `64KB` sample for `CRCcalcCmdxxx.txt` file in the reference. It should be like below:

#### CRCcalcCmd64KB.txt:

<p align="center">
<img src="./assets/images/CRCcalcCmd64KB.png" alt="ClassB Folder Structure" width="500"/>
</p>

#### CRCcalcCmd256KB.txt:

```txt
# CRCcalculate
Original.srec-fill 0xFF 0x00000 0x040000 # 256KB ROM fill by 0xFF-crop 0x00000 0x03FFFC
# CRCcalculate area-STM32-le 0x03FFFC-crop 0x3FFFC 0x40000
Original.srec
#-fill 0xFF 0x000000 0x03FFFC #-fill 0xFF 0x0000 0x0FFFC-Output addcrc.srec
```

#### CRCcalcCmd512KB.txt:

```txt
# CRCcalculate
Original.srec-fill 0xFF 0x00000 0x080000 # 512KB ROM fill by 0xFF-crop 0x00000 0x07FFFC
# CRCcalculate area-STM32-le 0x07FFFC-crop 0x7FFFC 0x80000
Original.srec
#-fill 0xFF 0x000000 0x07FFFC #-fill 0xFF 0x0000 0x0FFFC-Output addcrc.srec
```

<p align="center">
<img src="./assets/images/srec_exe_path.png" alt="ClassB Folder Structure" width="500"/>
</p>

- Building to generate an S record file from the `.elf` file. Here, the converted file name is `Original.srec`. This file is the input for the `SRecord` tool. You can make the project tree structure like below for CRC calculation:

<p align="center">
<img src="./assets/images/srec_directory.png" alt="ClassB Folder Structure" width="300"/>
</p>

<p align="center">
<img src="./assets/images/Project_Properties.png" alt="ClassB Folder Structure" width="750"/>
</p>

- Write line below to **Project** → **Properties** → **C/C++ Build** → **Settings** → **Build Step** → **Post-Build steps** → **Commands**:

```txt
arm-none-eabi-objcopy-O srec "${ProjName}.elf" "Original.srec" & {ProjDirPath}/src/ClassB/srec/srec_cat @${ProjDirPath}/src/ClassB/srec/CRCcalcCmd64KB.txt
```

- After building, `addcrc.srec` file will be created in the `srec` folder. This file contains the calculated CRC value at the end of the memory area.

### Capacitive Touch Tunning

If the project uses `CTSU` (Capacitive Touch Sensing Unit) peripheral, it is necessary to tune the CTSU after adding ClassB library to the project. Because ClassB library uses `CAC` peripheral for clock monitoring, and `CAC` and `CTSU` peripherals share the same clock source. Therefore, CTSU measurements may be affected by CAC operation.

- Open CapTouch Main from **Renesas Views** → **Renesas QE** → **CapTouch Main (QE)**:
- Modify `<project>.titcfg` file for used capacitive touch pins. Then start to Tunning process
using `Enable advanced tuning` option.

<p align="center">
<img src="./assets/images/Cap_Touch_Tuning.png" alt="ClassB Folder Structure" width="650"/>
</p>

- Set `Measurement Frequency` value to `4MHz` for all capacitive touch channels in example project. It provides to maintain touch detection **stability**. Tune capacitive touch senses with new parameters and `Output Parameter Files` to extract `qe_touch_config.c`, `qe_touch_config.h`, `qe_touch_define.h` files. Locate these files in project directory → `qe_gen` (Outside of the `src` folder).


- Reference of the channel increases or decreases in time according to environmental effects.
The determined threshold value is constant, therefore detection algorithm waits for the same
exceedance of the threshold (delta). The control time of the changes in reference can be
adjusted using the drift connection. Capacitive touch sense scanning drift can be changed. If
you increase this value algorithm responds more lately to environmental changes.

Optimum `Drift connection interval`: **70**

- Check **"Use Diagnostic"** code option after tuning and **"Get Output Parameter Files"**
- Edit the qe touch diagnosis output (example) code according to your project’s needs

#### ADC Checksum Mechanism to QE Touch Diagnosis

- Open **Project** → **configuration.xml** → **Stacks** → **New Stack** → **Driver** → **Analog** → ADC Driver on
r_adc
- Set the name of the stack as `g_adc_ctsu` and set the used channels.


---
<p align="center"><strong>Author:</strong> Atalay PABUŞÇU</p>