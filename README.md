# IoT Smart Pen (Gyroscope Handwriting Capture)

*A PIC18 + MPU6050 pen that digitizes handwriting and uploads it to a webpage.*

## Overview

A smart pen built on a PIC18 microcontroller and an MPU6050 gyroscope/accelerometer. Motion from writing is read over I2C, processed to detect handwritten numbers/letters, and uploaded to a webpage in real time.

**Tech & tools:** PIC18, MPLAB X, XC8, C, MPU6050, I2C, IoT.

## What's inside

- `MPU6050/` - MPU6050 driver (`MPU6050.c/.h`) and an example project (`Examples/MPU6050_raw.X`)
- `I2Cdev/` - I2C device-access layer (`I2Cdev.c/.h`)
- `docs/Proposal.docx` - project proposal

## How to use

1. Open the MPLAB X project under `MPU6050/Examples/MPU6050_raw.X` (MPLAB X + XC8).
2. Wire the MPU6050 to the PIC18 I2C pins; build and flash.
3. Read the raw motion output, then extend with the character-detection + web-upload step (see proposal).

## Status & notes

Compiler build artifacts were excluded. The gesture-to-character and web-upload layer described in the proposal is the part to finish/clean up.

---

*By Salma Farid — Mechatronics & Robotics Engineering, BUE / LSBU. This is coursework/graduation work shared as a portfolio; I'll keep refining it.*
