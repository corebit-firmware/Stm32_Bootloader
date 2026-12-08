STM32 Secure Boot Using a Secure Element

1. Project Overview

This project implements a hardware-assisted Secure Boot mechanism for an STM32 microcontroller using a cryptographic secure element.

The primary objective is to ensure that only authentic and untampered firmware is executed by the microcontroller. Before transferring control to the application, the bootloader validates firmware integrity and verifies its digital signature using the secure element.

The secure element provides protected cryptographic key storage and hardware-based cryptographic operations, reducing the risk of unauthorized firmware execution.

2. Hardware Components

Component

Description

STM32 MCU

Main microcontroller

Secure Element

Cryptographic secure element

I2C Interface

Communication between MCU and secure element

UART Interface

Debugging and status monitoring

3. Software and Development Tools

STM32CubeIDE

STM32 HAL Library

Embedded C

I2C Communication Protocol

UART Debug Interface

Secure Element Cryptographic Commands

4. Secure Boot Architecture

The bootloader performs multiple validation steps before executing the application firmware.

Secure Boot Sequence

MCU Reset

Bootloader Initialization

Read Application Header

Validate Firmware Magic Number

Check Firmware Size

Calculate and Verify CRC

Calculate SHA-256 Hash

Verify Firmware Digital Signature using the Secure Element

Validate all security checks

Transfer Execution to Application

If any required verification step fails, the bootloader prevents execution of the application firmware.

5. Secure Bootloader Flow Diagram

flowchart TD
    A([MCU Reset]) --> B[Bootloader Initialization]
    B --> C[Read Application Header]
    C --> D[Validate Magic Number]
    D --> E[Check Firmware Size]
    E --> F[Calculate and Verify CRC32]
    F --> G[Calculate SHA-256 Hash]
    G --> H[Verify Firmware Signature]
    H <--> I[Secure Element<br/>Protected Public Key<br/>Signature Verification via I2C]
    H --> J{All Security Checks Passed?}
    J -->|YES| K[Set Application Vector Table]
    K --> L[Initialize Application Stack Pointer]
    L --> M([Jump to Application])
    J -->|NO| N[Reject Firmware]
    N --> O[Block Application Execution]
    O --> P([Remain in Bootloader / Error State])

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style M fill:#dcfce7,stroke:#16a34a,color:#14532d
    style P fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    style I fill:#ede9fe,stroke:#7c3aed,color:#4c1d95

6. Application Header Structure

The application header contains the metadata required for firmware validation.

Field

Description

Magic Number

Identifies valid application firmware

Firmware Size

Defines application firmware size

Firmware Version

Identifies firmware version

CRC32

Detects accidental firmware corruption

SHA-256 Hash

Cryptographic firmware hash

Digital Signature

Used for firmware authentication

7. Role of the Secure Element

The secure element is used as a hardware security component for cryptographic operations.

Key responsibilities:

Secure storage of cryptographic keys.

Hardware-based digital signature verification.

Protection of private cryptographic key material.

Secure communication with the MCU through I2C.

Support for AES-128 cryptographic operations.

The firmware verification public key is provisioned in the designated secure element slot. The bootloader uses this key to authenticate the firmware signature.

8. Firmware Authentication Process

Firmware is prepared and digitally signed using the corresponding private key.

The signed firmware and authentication metadata are stored in application flash.

During startup, the bootloader calculates the firmware SHA-256 hash.

CRC32 is checked to detect accidental corruption.

The calculated hash and firmware signature are provided for cryptographic verification.

The secure element verifies the signature using the provisioned public key.

If verification succeeds, the bootloader transfers execution to the application.

Note: The firmware-signing private key remains protected outside the target device. The secure element stores the verification public key.

9. Security Features

Security Feature

Purpose

CRC32

Detects accidental firmware corruption

SHA-256

Generates a cryptographic firmware hash

Digital Signature

Authenticates firmware origin and integrity

Secure Element

Provides protected cryptographic key storage

Secure Boot

Prevents execution of unauthenticated firmware

AES-128

Supports encryption and secure data handling

10. Expected Boot Behavior

Successful Verification

Application header is valid.

Firmware size is within the allowed limit.

CRC verification passes.

SHA-256 hash matches the signed firmware.

Digital signature verification succeeds.

Application execution is permitted.

Failed Verification

Bootloader reports the verification error through UART.

Application execution is blocked.

MCU remains in the bootloader or enters the configured error-handling state.

11. Project Objectives

Implement hardware-assisted Secure Boot on STM32.

Authenticate firmware before execution.

Protect cryptographic keys using a secure element.

Detect firmware modification and corruption.

Establish a foundation for secure firmware update mechanisms.

Improve security for embedded and industrial applications.

12. Future Enhancements

Secure Firmware Over-The-Air (FOTA) Updates.

Firmware Version Validation.

Anti-Rollback Protection.

AES-Based Secure Data Communication.

Firmware Encryption and Decryption.

Secure Key Provisioning and Lifecycle Management.

13. Target Applications

Railway and Metro Embedded Systems.

Industrial IoT Devices.

Secure Embedded Controllers.

Industrial Control Systems.

Connected Microcontroller-Based Devices.

14. Author

Vishal

Embedded Firmware Engineer

Technologies: Embedded C | STM32 | STM32 HAL | I2C | UART | CRC32 | SHA-256 | AES-128 | Secure Boot | ATECC608A

This project demonstrates a hardware-assisted firmware authentication mechanism using an STM32 microcontroller and a cryptographic secure element.
