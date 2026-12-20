# AUTOSAR DIO Driver for TM4C123 (MCAL)

A Digital I/O driver for the TM4C123GH6PM that follows the AUTOSAR 4.0.3 MCAL specification.

## What it covers

- Standard AUTOSAR APIs: `Dio_Init`, `Dio_WriteChannel`, `Dio_ReadChannel`, `Dio_FlipChannel`, `Dio_GetVersionInfo`.
- Pre-compile configuration (`Dio_Cfg.h`) and post-build configuration (`Dio_PBcfg.c`) kept separate from the driver code.
- AUTOSAR file structure and types: `Std_Types.h`, `Platform_Types.h`, `Compiler.h`, version checks between modules.
- Development error detection through the DET module (`Det.c/.h`): uninitialised driver, invalid channel, NULL pointer.
- Module tests (`main.c`): assert-based test cases that check each API and each DET error code.

```
src/  Dio.c/.h, Dio_Cfg.h, Dio_PBcfg.c, Dio_Regs.h, Det.c/.h, Std_Types.h, Platform_Types.h, Compiler.h, main.c (tests)
```

## Tools

Embedded C · AUTOSAR 4.0.3 · TI Code Composer Studio · TM4C123GH6PM (ARM Cortex-M4F)

## Credits

AUTOSAR course exercise (Edges for Training), 2025, based on the course's student template and module tests by Mohamed Tarek (Edges for Training), whose author headers are kept.
