# BottleMate V2.0 — Smart Hydration Base & Android App

**Every sip, counted.**  
A connected smart hydration ecosystem that measures actual water consumption via load-cell sensing, adapts reminders dynamically, and synchronises seamlessly with a companion Android application.

<p align="center">
  <img src="media/hero/1.jpg" alt="BottleMate V2.0 finished product render" width="820" />
</p>

- **Course & Institution:** Electronic Product Design and Manufacture (Group 05) · Department of Electrical & Electronic Engineering, University of Peradeniya
- **Development Period:** October – November 2026 (Evaluated: 26 November 2026)
- **Live Product Website:** https://bottlemate.github.io/
- **Portfolio Project Showcase:** https://ssw6421.github.io/sithum-vitharana-portfolio/projects/bottlemate-v2/index.html

---

## Overview

BottleMate V2.0 takes a practical approach to everyday hydration. Rather than relying on static interval timers, the smart base measures **actual water intake** by tracking bottle weight changes and dynamically adjusts reminder timing around real drinking behaviour.

Building on BottleMate V1.0, Version 2.0 integrates **custom embedded hardware**, **load-cell and environmental sensing**, an interactive standalone physical UI, and a connected Android companion application into a complete product prototype.

### Research & Calculation Consistency
The goal and reminder model draws on published hydration guidance and the water-turnover study by **Yamada et al. (*Science*, 2022)**. Evaluation compared the embedded controller and Android application outputs against matching worked examples to verify **implementation consistency** across both platforms (rather than clinical or medical validation).

---

## Key Hardware & Software Highlights

| Subsystem | Implementation |
|---|---|
| **Microcontroller** | ESP32-C3 (Bluetooth LE + Wi-Fi) |
| **Weight Sensing** | 24-bit HX711 load-cell interface (automatic sip & refill detection) |
| **Local Display** | 128 × 64 animated OLED interface (countdowns, intake stats, environment, rotary menu) |
| **Visual Feedback** | 12-LED colour-coded light ring (progress, connectivity, reminder alerts) |
| **User Input** | Rotary encoder control for standalone calibration and menu navigation |
| **Mobile Companion App** | React, Vite, Capacitor, Three.js (3D body hydration visualisation), Bluetooth LE, Firebase |
| **Mechanical Enclosure** | Custom two-part circular assembly modelled in Autodesk Fusion 360 |

---

## My Contributions & Team

- **S.S. Vitharana (Sithum Vitharana)** — Electronic hardware and mechanical product design:
  - Electronic circuit and embedded hardware architecture
  - Custom two-layer PCB layout in **KiCad**
  - In-house PCB fabrication and physical hardware assembly
  - **Fusion 360** mechanical CAD modelling and internal packaging optimisation
  - Product prototyping, physical integration, and evaluation showcase
- **Team Collaborators (Group 05):** S.L. Adams, H.A.O.I.A. Hettiarachchi (collaborative development of embedded firmware logic, Android mobile application, and graphic packaging).

---

## Hardware & Two-Layer PCB Design

A custom **two-layer PCB** designed in KiCad integrates the ESP32-C3 controller, HX711 analog front-end, OLED header, rotary control interface, LED ring interface, environmental sensing, and power management directly around the circular mechanical footprint. Boards were fabricated **in-house** through copper pattern transfer, etching, drilling, assembly, and hardware bring-up.

| KiCad 3D View (Component Side) | PCB Copper & Routing Layout | KiCad 3D View (Opposite Side) |
|---|---|---|
| ![KiCad 3D component side](media/hardware/1.png) | ![PCB routing and copper layout](media/hardware/2.png) | ![KiCad 3D opposite side](media/hardware/3.png) |

<details>
<summary>Two-layer copper artwork exports (top &amp; bottom layers)</summary>

| Top Copper Layer | Bottom Copper Layer |
|---|---|
| ![Top copper artwork](media/hardware/4.png) | ![Bottom copper artwork](media/hardware/5.png) |

</details>

---

## Mechanical Enclosure Design (Fusion 360)

The enclosure was modelled in **Fusion 360** as a compact circular two-part housing integrating the load-cell weighing mechanism, custom PCB, rechargeable battery, OLED display window, rotary control ring, and diffused 12-LED ring.

| Internal Component Assembly | Exploded Product Visualisation |
|---|---|
| ![Internal assembly](media/mechanical/1.png) | ![Exploded visualisation](media/mechanical/2.jpg) |

| Upper Enclosure (STL Render) | Lower Enclosure (STL Render) |
|---|---|
| ![Upper enclosure](media/mechanical/3.png) | ![Lower enclosure](media/mechanical/4.png) |

---

## Smart Base & Animated OLED Interface

The BottleMate base operates standalone without requiring a phone nearby, using its rotary encoder, 12-LED ring, and 128 × 64 OLED screens to record sips, detect refills, show room temperature/humidity, and celebrate daily goals.

| Smart Base Top View | Illuminated Ring Side Profile |
|---|---|
| ![Smart base OLED and knob](media/smart-base/1.jpg) | ![Illuminated ring side profile](media/smart-base/2.jpg) |

| Home & Countdown | Sip Recorded | Refill Detected | Reminder Alert |
|---|---|---|---|
| ![OLED Home](media/oled-interface/1.jpg) | ![OLED Sip](media/oled-interface/2.jpg) | ![OLED Refill](media/oled-interface/3.jpg) | ![OLED Reminder](media/oled-interface/4.jpg) |

| Daily Intake Stats | Room Environment | Rotary Menu | Goal Reached |
|---|---|---|---|
| ![OLED Stats](media/oled-interface/5.jpg) | ![OLED Environment](media/oled-interface/6.jpg) | ![OLED Menu](media/oled-interface/7.jpg) | ![OLED Goal](media/oled-interface/8.jpg) |

> **Demo Video:** [Standalone Base & OLED Interface Demonstration (`media/firmware/1.mp4`)](media/firmware/1.mp4)

### Firmware Development Milestones
1. **Early Prototype:** Arduino Uno · load-cell weighing, calibration, and fixed reminders
2. **Connected Prototype:** ESP32-C3 · Bluetooth LE link and local sip history
3. **Feature Integration:** Wi-Fi backup, personalised hydration goals, and adaptive reminder scheduling
4. **Final V2.x Hardware:** Custom two-layer PCB, rotary encoder control, animated OLED UI, environmental sensing, and 12-LED light ring

---

## Companion Android Application

Built with **React, Vite, and Capacitor**, integrating **Bluetooth LE**, **Firebase**, and **Three.js** for personalised daily goals, guided bottle calibration, live intake sync, and dark/light themes.

| Dashboard (Light) | 3D Hydration Visualisation | Hydration Insights | Device & BLE Settings |
|---|---|---|---|
| ![App light home](media/app-light/1.jpg) | ![App 3D body](media/app-light/2.jpg) | ![App insights](media/app-light/3.jpg) | ![App BLE settings](media/app-light/4.jpg) |

| Sign In / Guest (Dark) | Personalised Goal | Bluetooth Pairing | Guided Calibration |
|---|---|---|---|
| ![App dark guest](media/app-dark/1.jpg) | ![App dark goal](media/app-dark/2.jpg) | ![App dark BLE](media/app-dark/3.jpg) | ![App dark calibration](media/app-dark/4.jpg) |

---

## Packaging, Documentation & Evaluation

Designed as a consumer-ready prototype kit (~**LKR 7,185** estimated prototype BOM and fabrication cost) with custom outer packaging, an A3 fold-out manual, an A5 quick-start guide, warranty card concept, and product rating label.

| Complete Kit & Docs | Live Evaluation Demo | Packaging Layout | A3 Fold-Out Manual |
|---|---|---|---|
| ![Evaluation kit](media/evaluation/1.jpg) | ![Live demo](media/evaluation/2.jpg) | ![Packaging panel](media/packaging/2.jpg) | ![A3 user manual](media/packaging/3.jpg) |

| Base & Packaging Display | Group 05 Evaluation Showcase | Product Website Preview | Team at Department |
|---|---|---|---|
| ![Base packaging display](media/evaluation/5.jpg) | ![Group 05 showcase](media/team/1.jpg) | ![Product website](media/website/1.jpg) | ![Team at DEEE](media/team/2.jpg) |

> **Evaluation Video:** [Product Evaluation & Live Demonstration (`media/evaluation/1.mp4`)](media/evaluation/1.mp4)

---

## Repository Structure

```text
bottlemate-v2/
├── README.md                  # Full project documentation & visual gallery
└── media/
    ├── captions.json          # Media caption manifest
    ├── hero/                  # Product hero render
    ├── smart-base/            # Finished smart base photographs
    ├── oled-interface/        # 8 OLED screen states
    ├── hardware/              # KiCad 3D views & top/bottom copper exports
    ├── mechanical/            # Fusion 360 internal assembly, exploded view & STL renders
    ├── firmware/              # Standalone interface demo video & poster
    ├── app-light/             # Android app light-theme screens
    ├── app-dark/              # Android app dark-theme screens
    ├── packaging/             # Box layout, A3 manual, A5 quick-start, warranty & rating label
    ├── website/               # Interactive BottleMate web showcase captures
    ├── evaluation/            # 26 Nov 2026 evaluation photos & demo video
    └── team/                  # Group 05 showcase photographs
```
