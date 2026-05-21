# TwinCAT 3 Industrial Control Projects

This repository contains two industrial automation projects developed using TwinCAT 3 (Structured Text) on a Beckhoff CX hardware platform with EtherCAT I/O modules.

## Project 1: Automated Access Control with Fire Safety Override
An automated facility entrance/exit control system designed with safety interlocks.
* **Hardware Modules:** EL1008 (Digital Inputs), EL2008 (Digital Outputs).
* **Key Logic:** Implemented `TP` pulse timers for timed door releases (5 seconds) upon card swipe. Features a deterministic safety override: a fire alarm trigger completely locks down entry access while forcing exit and emergency routes wide open.

## Project 2: High-Speed Analog-Controlled LED Chase Sequence
A dynamic, zero-delay running light sequence using real-time analog signal conditioning.
* **Hardware Modules:** EL3xxx (Analog Input), EL4xxx (Analog Output), EL2008 (Digital Outputs).
* **Key Logic:** Utilized a physical loopback setup (`analogOUT` feeding `analogIN`). Used `INT_TO_REAL` math to scale raw ADC values (0–32767) to a dynamic timing interval (20ms to 1000ms). Implemented the **Modulo (`MOD`)** arithmetic operator to eliminate execution cycle stutters, resulting in a continuous, zero-delay warp-around from LED 8 back to LED 1.
