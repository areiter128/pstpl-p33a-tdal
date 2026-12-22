The dsPIC33A TDAL supports the dsPIC33AK devices of the MC1, MC2, MC5, MPS2 and MPS5 product groups (e.g. dsPIC33AK128MC106 and dsPIC33AK512MPS506). It adapts itself to the target device of the project by conditional compilation.

- **Toolchain:** MPLAB® XC-DSC 3.30 or newer
- **Interface:** `xc_tdal.h`, included by the RTOS and the drivers
- **Contents:** core functions (`core`), device definitions (`devices`), peripheral drivers (`drivers`) and peripheral abstraction (`pal`)
- **Dependencies:** none; the TDAL is the lowest layer of the PowerSmart components
