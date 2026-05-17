# ESP32 Macro Pad PCB

A fully programmable 9-key macro pad with rotary encoder and display,
designed as a custom PCB in EasyEDA. Every key is remappable via firmware.

![3D Render](https://github.com/user-attachments/assets/fc7ca1d0-550e-4875-86a4-182d981dfc31)

## Features

- **MCU:** ESP-32 module
- **Keys:** 9 programmable tactile switches (3×3 grid)
- **Encoder:** Rotary encoder for volume / scroll control (push = button)
- **Display:** ICD display for real-time key feedback
- **Power:** Battery connector for portable use
- **Layers:** 2-layer PCB
- **Surface Finish:** Gold ENIG on blue PCB
- **Software:** Fully programmable key mapping via firmware

## PCB Screenshots

| PCB Layout | 3D Front | 3D Back |
|---|---|---|
| ![](https://github.com/user-attachments/assets/06cfc671-b949-46dd-8225-f6ddc6ad15a2) | ![](https://github.com/user-attachments/assets/fc7ca1d0-550e-4875-86a4-182d981dfc31) | ![](https://github.com/user-attachments/assets/128ad67d-7311-4324-8edf-b0a183672cca) |

## Design Decisions

| Decision | Reason |
|---|---|
| 3×3 grid layout | Balanced ergonomic reach for all 9 keys |
| Rotary encoder top-center | Natural thumb/index access for volume control |
| Gold ENIG finish | Better contact reliability for tactile switch pads |
| Battery connector | Enables wireless / portable use cases |

## Files

| File/Folder | Description |
|---|---|
| [Gerber_Macro-Pad_PCB_Macro-Pad_2026-05-11.zip](https://github.com/user-attachments/files/27866841/Gerber_Macro-Pad_PCB_Macro-Pad_2026-05-11.zip) | Production-ready Gerber files |


## Tools

- EasyEDA STD
- ESP32 Arduino framework for firmware

## Author

**Simhadri Dharahaas** — ECE Undergraduate | PCB Design & Embedded Systems
[LinkedIn](https://www.linkedin.com/in/dharahaas-simhadri-b17b4b358?utm_source=share_via&utm_content=profile&utm_medium=member_android)
