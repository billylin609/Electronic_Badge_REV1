# Abstract

This project is inspired by [Rhodes Island Electronic Passport](https://github.com/rhodesepass).
The objective is to create a similar project in Canada. Display and other parts
are very accessible in Mainland China but some critical components are hardly
accessible in Canada. Including but not limited to:

- Express PCB Prototyping Service
- Low Cost Hardware: 3.7" LCD Display, Low-Power Linux Core

# Project Scope

This is the rev~1 for this project. The end goal is to create a low power and
cheap real-time Linux device and Hardware with LVGL. But for the first revision
and potentially the second revision we are going to root the project using CircuitPy
and RTOS(pyRTOS). Second revision will focus more on the high performance C/CPP
variant or potentially trying out rust if applicable.

# Objective

For rev~1, the project are scoped as following:

- Hardware
  - Acrylic Casing
  - Full System Integration
    - Display Board
    - Battery Charging/Discharging Board
    - Battery
    - User Define Button
    - Lanyard Solution
- Firmware/Software
  - RTOS Support
  - R/W from MicroSD
  - Content Display
    - Backend Rendering Solution
    - Frontend Display(Banner + Image/Gif Rendering)
    - Compatibility to Load Wallpaper Engine Images
  - Adaptive Light Display
  - Battery Power Management and Estimation

# Project BOM

- [Adafruit PyPortal](https://learn.adafruit.com/adafruit-pyportal/overview)
- [AdaFuit Eval TPS61090](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-powerboost.pdf)

# Challenges

The hardware purchased for rev~1 provide natural Arduino and CircuitPy[^1]
support. CircuitPy was selected due to the convenience and popularity in recent
Python community and the ease of prototyping.
 
The board come with two core working in parallel:

- Main Core: SAMD51 Cortex M4
- Connectivity Core: ESP32 WI-FI

The two core and glued together via SPI and UART on Serial~1.

# Footnotes

[^1]: CircuitPy is a MicroPython variant created by Adafruit aiming to better
support Python development for embedded device.

# Documentation Change Log

- 2026-05-06T2:30pm