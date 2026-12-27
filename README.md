# Xiaozhi ESP32 AI Voice Assistant (Firmware Release)

Pre-built ESP32 firmware package for an AI voice assistant connected with **xiaozhi.me**, using **ESP32 DevKit V1**, **INMP441**, **MAX98357A**, **Speaker**, **Touch Sensor**, and a **0.96" OLED Display**.

## Demo Video
- Watch demo: `<https://www.linkedin.com/posts/deepanshu-kayal-434749334_iot-embeddedc-arduino-activity-7542193443343753216-f_2g?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFQdlygBOf-stCMB49So_3F9KJJAUodJoDc>`

> Note: Source C++ files are not included here because only the compiled `.bin` firmware image is available.

## Hardware Components
- **ESP32 DevKit V1** – Main controller
- **INMP441** – I2S MEMS microphone
- **MAX98357A** – I2S Class-D audio amplifier
- **Speaker** – Audio output (4Ω/8Ω, ~2–3W)
- **Touch Sensor** – Manual trigger / interaction input
- **0.96" OLED Display (I2C)** – Status & pairing display
- **xiaozhi.me** – AI console / pairing platform

## Connections (Verify Against Your Firmware Build)
| Module | Pin | Connect To | Notes |
| --- | --- | --- | --- |
| INMP441 | VDD, GND, L/R | 3.3V, GND, GND | Left channel; do not use 5V |
| INMP441 | SCK, WS, SD | Firmware I2S RX pins | Match firmware config |
| MAX98357A | VIN, GND | 5V (or spec), Common GND | Shared ground required |
| MAX98357A | BCLK, LRC, DIN | Firmware I2S TX pins | Match firmware config |
| Speaker | +, - | MAX98357A output | Keep wiring short |
| 0.96" OLED | VCC, GND, SDA, SCL | 3.3V, GND, I2C SDA, I2C SCL | Match board I2C pins |
| Touch Sensor | VCC, GND, OUT | 3.3V, GND, Trigger GPIO | Match firmware config |

## How to Flash `.bin`
1. Download the `.bin` file from **Releases**.
2. Connect **ESP32 DevKit V1** via a data USB cable and select its COM port.
3. Flash using `esptool` or Espressif Flash Download Tool (check whether your image is a merged `0x0` image or app-only `0x10000`).
4. Complete Wi-Fi setup and pair the device in **xiaozhi.me**.
