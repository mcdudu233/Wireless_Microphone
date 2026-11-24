# Wireless Lavalier Microphone

[简体中文](README.md) | **English**

<img width="1672" height="941" alt="cover" src="https://github.com/user-attachments/assets/326d9f95-49ee-4340-9ab0-56c62b9cce5d" />

This repository contains the source code for an open-source wireless lavalier microphone. The complete open-source hardware project is available on [OSHWHub](https://oshwhub.com/dudu233/wireless-microphone). If you find this project useful, please consider giving it a **Star**!

The wireless lavalier microphone consists of a transmitter and a receiver. The transmitter captures and transmits audio, while the receiver receives, outputs, and records audio. Both devices use the ESP32-S3 as their main controller and transmit lossless audio data over Wi-Fi (150 Mbps) or Bluetooth (2 Mbps). The transmitter supports lossless microphone audio encoding at up to 192 kHz (32-bit). The receiver supports audio output at up to 384 kHz (32-bit), and can also function as a USB audio device.

## Directory Structure

The project root directory contains:

- [Transmitter](https://github.com/mcdudu233/Wireless_Microphone_Transmitter.git) --> Transmitter source code (currently included as a Git submodule)
- [Receiver](https://github.com/mcdudu233/Wireless_Microphone_Receiver.git) --> Receiver source code (currently included as a Git submodule)
- [LICENSE](https://github.com/mcdudu233/Wireless_Microphone/blob/main/LICENSE) --> License
- [README.md](https://github.com/mcdudu233/Wireless_Microphone/blob/main/README.md) --> Project documentation (Chinese)

## Download & Build

This project is developed with PlatformIO and uses both the Arduino and ESP-IDF frameworks.

### Download Prebuilt Firmware

All releases are published in this repository's **[Releases](https://github.com/mcdudu233/Wireless_Microphone/releases)** section. Releases in the submodule repositories are not updated; download the firmware directly from this repository.

Use Espressif's official Flash Download Tool to flash the firmware. Select **ESP32-S3** to open the main interface, then write either `Receiver.bin` or `Transmitter.bin` to address `0x0`. For best performance, the recommended settings are **SPI SPEED: 80MHz** and **SPI MODE: QIO**.

### Build from Source

1. Open the **Transmitter** or **Receiver** project in Visual Studio Code.

   This project should be opened with **Visual Studio Code**. If you have not installed it yet, download and install it first.

   After installing Visual Studio Code, install the **PlatformIO** extension from the Extensions panel on the left.

   Follow the prompts to reopen the project. PlatformIO will automatically download the required dependencies and other files. Please wait for this process to finish before building or uploading the firmware.

2. Modify the source code *(if needed)*.

   Refer to the **Directory Structure** described in the project's **README.md** files to get a quick understanding of how the code works, then make any changes you need.

3. Click **Build** in the bottom-left status area or in the PlatformIO panel to compile the project.

   Use PlatformIO's built-in **Build** command. It will automatically download the required dependencies and compile the firmware. If you encounter any issues, feel free to submit an **Issue**.

## Related Links

- [Project Overview](https://oshwhub.com/dudu233/wireless-microphone)
- [Open-Source Firmware](https://github.com/mcdudu233/Wireless_Microphone.git)
- [Firmware Downloads](https://github.com/mcdudu233/Wireless_Microphone/releases)
- [My Blog](https://www.mcso.top/)
