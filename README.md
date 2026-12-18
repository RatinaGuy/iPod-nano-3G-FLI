# iPod Nano 3G — Rockbox Compatibility Research

### Exploring the hardware, understanding the NAND, and bringing new life to a classic iPod.

## About the Project

The iPod Nano 3rd Generation is a piece of Apple's hardware history, representing an era when portable music players had a distinct identity and purpose. Despite its age, the device remains an interesting platform for experimentation, hardware research, and open-source development.

This project focuses on investigating and developing Rockbox compatibility for the **iPod Nano 3rd Generation (MA978)**, with particular attention to its NAND flash memory architecture and the challenges associated with identifying and validating previously unrecognized memory configurations.

Rockbox is an open-source firmware project that provides an alternative operating environment for supported digital audio players. However, bringing Rockbox to hardware that is not fully recognized by its existing infrastructure requires more than simply compiling and installing a bootloader. It requires understanding the underlying hardware, examining its storage architecture, and ensuring that the firmware interacts with the device safely.

That is precisely what this project aims to explore.

## The Challenge: Unrecognized NAND Flash

One of the central challenges encountered during this investigation concerns the iPod Nano 3G's internal NAND flash memory.

During hardware identification, the device returned the following NAND identification sequence:

`0000D52C 0000D52C 00000000 00000000`

The manufacturer identifier corresponds to Micron (`0x2C`), but the complete identification sequence is not recognized by the existing validation mechanisms being investigated in Rockbox.

This presents an important technical problem: identifying the manufacturer alone is insufficient to establish the complete memory geometry or guarantee compatibility with the existing NAND handling implementation.

Understanding the chip requires investigating several hardware characteristics, including:

- NAND identification data and extended identification bytes.
- Page and spare-area sizes.
- Block and bank organization.
- Memory capacity and physical geometry.
- NAND controller communication and read operations.
- Compatibility with Rockbox's existing NAND validation mechanisms.

The objective is to understand how these characteristics relate to the device's Flash Translation Layer (FTL) and whether the existing Rockbox infrastructure can be adapted to recognize the installed memory.

## Research and Development

The project involves examining and building upon Rockbox's existing source code, particularly the implementation for the iPod Nano 3rd Generation and its NAND storage subsystem.

Relevant areas of investigation include:

- `firmware/target/arm/s5l8702/` — hardware-specific implementation for the S5L8702 platform.
- `nand-nano3g.c` — Nano 3G NAND handling.
- `nand_vendor.c` and `nand_vendor.h` — NAND manufacturer and identification-related functionality.
- `nand-check-nano3g.c` — NAND identification and validation procedures.
- `nand-target.h` — NAND target definitions.
- `ftl-nano3g-v2.c` — Nano 3G Flash Translation Layer implementation.
- `ftl-apple-nano3g.c` — Apple-specific NAND and FTL implementation.

An important part of the work involves examining how Rockbox identifies NAND devices, how it validates supported configurations, and what conditions must be satisfied before a chip can be considered compatible.

Rather than assuming that an unrecognized identification sequence necessarily represents incompatible hardware, the investigation explores whether the missing recognition is related to the validation database, the chip's geometry, or the existing NAND implementation.

## A Read-Only Approach to Hardware Investigation

Data integrity is a central consideration throughout this project.

Before attempting to establish compatibility with the existing NAND implementation, the investigation prioritizes identifying and examining the device's storage characteristics through read-only operations.

The intention is to understand the hardware without unnecessarily modifying its contents or risking the data stored on the device.

This approach also provides an opportunity to investigate how host-side diagnostic tools and device-side firmware can be used together to examine low-level hardware information.

Any future write-related testing would require separate validation and appropriate safeguards.

## Development Environment

The project is developed primarily on macOS, using command-line development tools and the Rockbox source tree.

The development workflow includes:

- Git and GitHub for source control.
- C and embedded

# Useful sources

https://github.com/giek2000/Nano3Rockbox - original Rockbox support for iPod Nano 3G

https://freemyipod.org/wiki/Nano_3G - overview of iPod Nano 3G


# Credits

Huge thanks to giek2000 who built RockBox support for iPod Nano 3G. Without him this project would have been unbearably hard to accomplish.
