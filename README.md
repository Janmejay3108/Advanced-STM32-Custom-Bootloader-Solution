# Advanced STM32 Custom Bootloader Solution

This comprehensive STM32 bootloader implementation provides a powerful and flexible firmware updating system for STM32 microcontrollers. The solution supports dual communication interfaces (USART and CAN protocols), making it adaptable to various embedded system architectures and deployment scenarios.

The project features an intuitive Qt-based desktop application that streamlines the firmware flashing process. This cross-platform GUI tool simplifies hex file management and provides real-time feedback during the programming sequence, significantly improving the development workflow.

![Alt text](STM32-Custom-Bootloader-GUI.png)

## 📋 Table of Contents
- [🚀 Key Features](#-key-features)
- [🔧 CAN Bootloader Implementation](#-can-bootloader-implementation)
- [⚡ Quick Start - CAN Protocol](#-quick-start---can-protocol)
- [🔧 USART Bootloader Implementation](#-usart-bootloader-implementation)
- [⚡ Quick Start - USART Protocol](#-quick-start---usart-protocol)

## 🚀 Key Features

- **🔄 Dual Protocol Support**: Seamlessly switch between USART and CAN communication interfaces depending on your system architecture and requirements

- **📁 Intelligent Hex File Management**: Advanced Qt-based GUI application with built-in hex file parser, providing automated validation and optimized transmission protocols

- **🛡️ Robust Error Handling**: Comprehensive error detection and recovery mechanisms ensure reliable firmware updates even in challenging environments

- **⚙️ Configurable Parameters**: Extensive configuration options for baudrates, timeouts, and protocol-specific settings


## 🔧 CAN Bootloader Implementation

### Firmware Update Workflow:
1. **Communication Bridge**: Desktop application interfaces with USART-to-CAN converter board for protocol translation
2. **Image Validation**: System checks flash memory for valid application image flag status
3. **Timeout Management**:
   - Valid image present: Waits for configurable timeout period (defined in BL_Config.h) for update commands
   - Invalid/corrupted image: Enters indefinite listening mode for recovery commands
4. **Secure Erase Process**: Bootloader performs controlled flash sector erasure before new image installation
5. **Progressive Upload**: New firmware transmitted in optimized chunks with verification
6. **Validation & Launch**: Sets valid image flag and performs secure jump to new application


## ⚡ Quick Start - CAN Protocol

### 🛠️ Setup Instructions:

1. **Repository Setup**
```bash
git clone github.com/Janmejay3108/STM32-Custom-Bootloader
cd STM32-Custom-Bootloader
```

2. **Bootloader Configuration**
   - Navigate to `BL_Config.h` and set `BOOTLOADER_TYPE` to `CAN_BOOTLOADER`
   - Configure CAN parameters (baudrate, device ID, GPIO pins) as needed
   - Adjust timeout settings for your specific use case

3. **Hardware Programming**
   - Import the STM32CubeIDE project (optimized for STM32F407VG)
   - Compile and flash the bootloader to your target microcontroller
   - Verify successful installation

4. **GUI Application Usage**
   - Build and launch the Qt-based flasher application
   - Click **"Refresh"** to scan for available devices
   - Select your target board from the dropdown menu
   - Establish connection using **"Connect"** button
   - Load your application hex file via **"Browse Hex File"**
   - Switch communication mode to **CAN**
   - Configure the appropriate device ID
   - Initiate firmware update with **"Flash Image"**


## 🔧 USART Bootloader Implementation

### Advanced Dual-Flag System:
1. **Flag Management**: Two critical flags control the update process:
   - **Image Validity Flag**: Indicates current application integrity status
   - **Update Request Flag**: Signals pending firmware update requirement

2. **Update Initiation**: GUI application communicates update availability to running application

3. **Controlled Reset Sequence**: Application sets update flag and triggers system reset for safe transition

4. **Bootloader Decision Logic**: Post-reset analysis of both flags determines operational mode:
   - Update flag set → Enter programming mode
   - Valid image + no update flag → Direct application launch

5. **Secure Programming Sequence**:
   - Establish bootloader communication link
   - Execute controlled application area erasure
   - Transfer new firmware with integrity verification
   - Set validity flag and perform application handover

6. **Automatic Recovery**: System automatically boots to valid application on subsequent resets


## ⚡ Quick Start - USART Protocol

### 🛠️ Development Setup:

1. **Source Code Acquisition**
```bash
git clone github.com/Janmejay3108/STM32-Custom-Bootloader
cd STM32-Custom-Bootloader
```

2. **Protocol Configuration**
   - Edit `BL_Config.h` and set `BOOTLOADER_TYPE` to `USART_BOOTLOADER`
   - Configure USART parameters (baudrate, GPIO pins, DMA settings)
   - Ensure proper memory mapping alignment

3. **Firmware Installation**
   - Load the STM32CubeIDE project (STM32F407VG target)
   - Build and program the bootloader firmware
   - Verify successful deployment

4. **Application Development**
   - Launch the desktop flasher utility
   - Use **"Refresh"** to detect connected hardware
   - Select target device from available options
   - Establish communication via **"Connect"**
   - Load application hex file using **"Browse Hex File"**
   - Execute firmware update with **"Flash Image"**

### ⚠️ Important Integration Notes:
- Target applications must invoke `BL_Init_v()` during initialization
- Linker script memory layout must align with `BL_Config.h` flash addressing
- Ensure proper memory partitioning between bootloader and application spaces
