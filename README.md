# Traffic Light Control System (Embedded Systems)

## Overview
This project implements a **traffic light control system with pedestrian crossings** on an STM32 microcontroller.  
The system manages car traffic and pedestrian requests using **finite state machines (FSMs)**, ensuring safe transitions between traffic lights and coordinated pedestrian crossings.

The software is structured in a **layered architecture**, separating application logic from hardware-specific drivers. 
Traffic and pedestrian lights are controlled via **SPI-driven shift registers**, while car presence and pedestrian buttons are read through GPIO inputs. 
Timing is handled using **non-blocking system ticks**.

The project was developed as part of an embedded systems course and focuses on **real-time behavior, hardware–software interaction, and structured embedded design**.

## Technologies
- C (Embedded)
- STM32 (HAL)
- SPI, GPIO
- Finite State Machines
