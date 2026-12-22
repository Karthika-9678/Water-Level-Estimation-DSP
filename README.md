# Automatic Water Tank Level Estimation and Pump Control

### Using a Differential-Pressure Sensor and ESP32

## Overview

This project presents an IoT-based water tank monitoring system that estimates water level continuously using a single differential-pressure sensor and an ESP32.

Unlike conventional threshold-based systems that use multiple sensors at different tank heights, this approach uses hydrostatic pressure measurement to estimate the water level and volume continuously.

A key challenge addressed in this project is the pressure disturbance caused by tap usage. Digital signal processing and adaptive compensation techniques are used to distinguish actual water-level changes from pressure spikes and drops.

## Problem Statement

Pressure-based water-level measurement can be affected by:
- Sudden pressure spikes during tap operation.
- Pressure drops while water flows through the plumbing system.
- Slow pressure recovery after a tap is closed.
- Noise and fluctuations in sensor readings.

These disturbances can lead to inaccurate water-level estimation and unreliable pump-control decisions.

## Proposed Solution

The system integrates:
- **Differential-pressure sensor:** Measures hydrostatic pressure at the tank base.
- **ESP32:** Acquires sensor data and performs real-time processing.
- **Digital filtering:** Uses ADC averaging and a 10-second median filter to suppress noise and spikes.
- **Tap-event detection:** Identifies pressure disturbances caused by tap operation.
- **Adaptive compensation:** Estimates pressure offsets and compensates for tap-related disturbances.
- **Cloud monitoring:** Designed to transmit water level, volume, and pump status for remote monitoring.

## Digital Signal Processing Techniques

The project explores:
1. ADC averaging for sensor-noise reduction.
2. Median filtering for rejecting transient spikes.
3. Quiet-condition detection using adaptive thresholds.
4. Tap opening and closing event classification.
5. Offset estimation and recovery compensation.
6. Robust median-slope estimation for drain-rate learning.
7. Exponential smoothing for reducing rapid output fluctuations.

## Results

The proposed compensation algorithm significantly improved water-level estimation accuracy.

| Performance Metric | Before Compensation | After Compensation |
|---|---:|---:|
| RMS level error | 228 L | 30 L |
| Worst-case error | 1,160 L | 78 L |
| Error during tap operation | 330 L | 36 L |

The final smoothing stage also reduced the largest one-second level change from 12.7 L to 2.5 L.

The achieved RMS error of approximately 30 L corresponds to around 0.3% of the 10,280 L tank capacity.

## Applications

- Automatic water pump control
- Real-time water-level monitoring
- Water consumption analysis
- Leak detection
- Pump performance monitoring
- Remote alerts and reporting

## Technologies Used

- ESP32
- Differential-pressure sensor
- Embedded C/C++
- Digital Signal Processing
- Sensor data acquisition
- IoT and cloud monitoring

## Repository Contents

- `DSP_Presentation.pptx` – Project presentation.
- `DSP_Project_Report.pdf` – Detailed project report.

## Team

**Group 2 – S5 ECE-B**

Government Engineering College, Thrissur


Electronics and Communication Engineering

