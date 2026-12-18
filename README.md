# TEXA | Wi-Fi RC Controller

<p align="center">
  <strong>A Wi-Fi based radio control system for custom UAVs and multirotor platforms.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32--C3-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Interface-Web%20Controller-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Channels-6-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Communication-WebSocket-purple?style=for-the-badge" />
</p>

## Overview

**TEXA** is an experimental Wi-Fi based radio control system designed to provide an alternative way of controlling custom flight controllers, quadcopters, and UAV platforms.

The system uses an **ESP32-C3 Super Mini** as a wireless receiver and a smartphone as the transmitter. Instead of requiring a conventional RC transmitter and receiver, the pilot can control the aircraft through a dedicated web-based interface running directly in a mobile browser.

The ESP32-C3 receives real-time control commands over Wi-Fi and converts them into six independent PWM outputs, allowing it to interface with compatible flight controllers just like a conventional RC receiver.

TEXA is designed around simplicity, low hardware cost, and easy integration with custom UAV electronics.

## Key Features

- **Wireless Control:** Control your aircraft using a smartphone over a local Wi-Fi network.
- **No Dedicated RC Transmitter Required:** Use a mobile browser as the control interface.
- **Six Independent Channels:** Roll, Pitch, Throttle, Yaw, AUX1, and AUX2.
- **PWM Output:** Independent PWM signals compatible with supported RC input systems.
- **Real-Time Communication:** WebSocket-based communication between the mobile interface and ESP32.
- **Dual Mobile Interfaces:** Dedicated lightweight web interface for Android and an iOS-oriented interface.
- **Three-Position AUX Controls:** LOW, MID, and HIGH states for auxiliary channels.
- **Failsafe Protection:** Returns outputs to predefined safe values when communication is lost.
- **Standalone Access Point:** No external router or internet connection required.

## System Architecture

TEXA consists of three main components:

1. **Mobile Web Controller:** Provides virtual joysticks and auxiliary controls.
2. **ESP32-C3 Receiver:** Receives commands over Wi-Fi and processes channel values.
3. **Flight Controller:** Receives the six PWM signals and performs the actual flight-control operations.

The ESP32-C3 acts only as a receiver and signal generator. It does not perform PID stabilization, motor mixing, or flight-control calculations.

```text
        Smartphone
   (Android / iOS Browser)
             |
             | Wi-Fi
             |
       WebSocket :81
             |
             v
      ESP32-C3 Super Mini
       Wi-Fi Receiver
             |
       Six PWM Outputs
             |
             v
       Flight Controller
             |
       Motor / Servo Control
```

## Hardware

The current implementation is based on:

- ESP32-C3 Super Mini
- Smartphone (Android or iOS)
- Compatible flight controller with PWM receiver inputs
- Appropriate power supply and signal connections

## Channel Configuration

The system provides six independent output channels.

| Channel | Function | ESP32-C3 GPIO |
|---|---|---|
| CH1 | Roll | GPIO 0 |
| CH2 | Pitch | GPIO 1 |
| CH3 | Throttle | GPIO 3 |
| CH4 | Yaw | GPIO 4 |
| CH5 | AUX1 | GPIO 5 |
| CH6 | AUX2 | GPIO 10 |

**Note:** GPIO assignments correspond to the current firmware configuration. Verify pin availability and board-specific restrictions before building the hardware.

## PWM Specifications

| Parameter | Value |
|---|---|
| PWM Frequency | 65 Hz |
| Minimum Pulse Width | 1063 µs |
| Center Pulse Width | 1495 µs |
| Maximum Pulse Width | 1925 µs |
| Channel Count | 6 |
| Logic Level | 3.3V |

The pulse-width range is based on measurements from a conventional RC transmitter/receiver setup.

### Channel Behavior

- Roll: Centered around 1495 µs.
- Pitch: Centered around 1495 µs.
- Throttle: 1063–1925 µs.
- Yaw: Centered around 1495 µs.
- AUX1: Three-position output.
- AUX2: Three-position output.

AUX channels use the following values:

| State | Pulse Width |
|---|---:|
| LOW | 1063 µs |
| MID | 1495 µs |
| HIGH | 1925 µs |

## Wireless Communication

TEXA creates its own Wi-Fi access point.

| Parameter | Configuration |
|---|---|
| SSID | `TEXA_FC` |
| Password | `texa12345` |
| ESP32 IP Address | `192.168.4.1` |
| HTTP Port | 80 |
| WebSocket Port | 81 |
| Command Update Rate | 50 Hz |

The mobile interface sends channel values through a WebSocket connection approximately every 20 milliseconds.

The communication packet follows this structure:

```text
roll,pitch,throttle,yaw,aux1,aux2
```

This structure allows each channel to be updated independently.

## Failsafe System

Reliable communication is essential in any aircraft control system.

TEXA includes a communication timeout mechanism. If no valid control data is received for approximately 750 milliseconds, the receiver switches its PWM outputs to predefined failsafe values.

| Channel | Failsafe Value |
|---|---:|
| Roll | 1495 µs |
| Pitch | 1495 µs |
| Throttle | 1063 µs |
| Yaw | 1495 µs |
| AUX1 | 1495 µs |
| AUX2 | 1495 µs |

**Important:** These are receiver-side fallback values, not a complete aircraft safety system. The flight controller must independently implement and validate its own failsafe behavior.

## Software Requirements

To compile and upload the firmware, you need:

- Arduino IDE
- ESP32 Arduino Core 3.x
- ESP32C3 Dev Module board definition
- WebSockets library by Markus Sattler (Links2004)

### Installation

1. Install Arduino IDE.
2. Install the ESP32 board package.
3. Select `ESP32C3 Dev Module`.
4. Install the WebSockets library.
5. Open the appropriate TEXA firmware sketch.
6. Select the correct COM port.
7. Compile and upload the firmware to the ESP32-C3.

## Connecting to TEXA

1. Power on the ESP32-C3.
2. Open Wi-Fi settings on your smartphone.
3. Connect to the `TEXA_FC` network.
4. Enter the password `texa12345`.
5. Open the mobile browser.

**Android interface:**

```text
http://192.168.4.1/android
```

**iOS interface:**

```text
http://192.168.4.1/
```

The available routes depend on the firmware version installed on the ESP32.

For detailed instructions, refer to the Android and iOS README files included in this repository.

## Safety Notice

TEXA is an experimental wireless control project intended for development, testing, and educational purposes.

- Always remove propellers during initial testing.
- Verify all PWM outputs before connecting the receiver to a flight controller.
- Test communication loss and failsafe behavior on the ground.
- Confirm voltage compatibility and common ground connections.
- Wi-Fi communication may experience latency, interference, or connection loss.
- Do not rely on this system for safety-critical or high-risk flight operations without extensive validation.

The failsafe mechanism does not guarantee safe flight behavior.

## Project Goals

The main goal of TEXA is to explore a low-cost, accessible, and customizable alternative to conventional RC receiver systems.

Future development may include:

- Improved wireless communication reliability.
- More advanced connection monitoring.
- Configurable channel calibration.
- Customizable control layouts.
- Additional receiver protocols.
- Dedicated hardware integration.

## License

This project is intended to be shared and developed collaboratively.

Please check the repository's license file for the applicable terms of use.

## Acknowledgements

Developed as part of the **TEXA UAV and Aerospace Projects** initiative.

**TEXA — Engineering Your Own Flight Control.**
