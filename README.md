# USBlue
USBlue is a DIY project that allows you to convert wired Human Interface Devices (HID) or compatible devices to wireless with your own hands (and **YOUR OWN MONEY** 💸).

## Purpose
USBlue is designed for users who have wired USB-A devices (or other devices via USB-A adapters) and want to make them wireless using Bluetooth.

## What items are used in this project?
* **ESP32-S3 Microcontroller** (Standard DevKit with dual Type-C ports. While an ESP32-S3 SuperMini works conceptually, this project is officially designed around the standard version)
* **21700 DIY Power Bank Board / Case** (Any brand with Type-C 10W/22.5W PD input and USB-A output)
* **1 to 4 cells of 21700 Batteries** (e.g. 3.7V 4500mAh per cell)
* **USB-C to USB-A OTG Adapter** (With power pass-through / "Play & Charge" support to connect USB devices to the ESP32)
* **Short USB-A to USB-C Cable** (To route 5V power from the Power Bank board's USB-A output to the OTG adapter's Type-C input)
* **OLED Display** (I2C interface, for system status visualization)
* **Blue and Green LEDs** (For Power and Bluetooth connection status indicators)
* **Jumper Wires** (Female-to-female, to connect the OLED and LEDs without soldering)
* **USB-C Extender Cable (for ESP32)** (Male-to-female, highly recommended for easy access to the ESP32's UART port for firmware upgrades, resets, and bypass-powering without disrupting the wiring assembly)
* **USB-C Extender Cable (for Power Bank)** (Male-to-female, for connecting to the Power Bank's Type-C charging port from the outside of the enclosure)
* **3D Printer or 3D Print Shop** (Optional, if you want to manufacture the custom enclosure)
