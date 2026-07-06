# BLE Mesh Proof of Concept using ESP32 & ESP32-C3

This repository contains the implementation of two Proof of Concepts (PoCs) utilizing Bluetooth Low Energy (BLE) Mesh architecture on Espressif hardware.

## Project Overview

*   **PoC 1: Smart Light Control** - Demonstrates basic mesh network setup where a central Controller can provision and control Light Nodes.
*   **PoC 2: Emergency Alert** - Expands upon PoC 1 to introduce physical hardware interrupts and Group Messaging, allowing the Controller to broadcast an emergency alert to all connected nodes simultaneously.

## Hardware Requirements

1.  **Controller Node:** 1x **ESP32-C3** Development Board
2.  **Light Node(s):** 1x or more **ESP32** (WROOM-32) Development Board(s)

## Project Structure

The repository is split into two distinct ESP-IDF projects:

*   `controller_node/`: The firmware for the ESP32-C3. Acts as the Mesh Provisioner and the Emergency Alert broadcaster.
*   `light_node/`: The firmware for the ESP32. Acts as an unprovisioned Generic OnOff Server that responds to group messages.

## Features Implemented

### Controller Node (ESP32-C3)
*   **Auto-Provisioning**: Automatically scans for unprovisioned devices with a matching UUID prefix and adds them to the network.
*   **App Key & Group Binding**: Automatically binds the provisioned node's models to the App Key and subscribes them to the designated Group Address (`0xC000`).
*   **Hardware Interrupt**: Configures the built-in BOOT button (GPIO 9) to trigger an Interrupt Service Routine (ISR).
*   **FreeRTOS Integration**: Uses Task Notifications to safely offload the BLE Mesh broadcasting logic from the ISR to a dedicated task (`poc_alert_task`).
*   **Broadcast Messaging**: Sends a Group Address broadcast to turn the alert ON, waits 5 seconds, and automatically broadcasts to turn it OFF.

### Light Node (ESP32)
*   **Generic OnOff Server**: Implements the standard BLE Mesh Generic OnOff Server model.
*   **Hardware Mapping**: Maps the received OnOff state directly to the physical built-in blue LED on the ESP32 board (GPIO 2).
*   **Visual Alert**: Turns the LED solid ON when an alert is received, and OFF when the alert is cleared.

## Setup & Flashing Instructions

This project requires the **ESP-IDF v5.5 framework**.

### 1. Flash the Light Node (ESP32)
Navigate to the `light_node` directory and flash the board (replace `COMx` with your ESP32's COM port):
```bash
cd light_node
idf.py -p COMx flash monitor
```

### 2. Flash the Controller Node (ESP32-C3)
Open a new terminal, navigate to the `controller_node` directory, and flash the board (replace `COMy` with your ESP32-C3's COM port):
```bash
cd controller_node
idf.py -p COMy flash monitor
```

### 3. Usage & Testing
1. Ensure both boards are powered on and physically close to each other.
2. The Controller will automatically discover and provision the Light Node.
3. Wait for the Controller terminal to display: `>>> Press the BOOT button to send an Emergency Alert! <<<`
4. Press the physical **BOOT button** on the ESP32-C3.
5. The ESP32's built-in blue LED will illuminate solid ON for 5 seconds to indicate the Emergency Alert was received successfully.
