HeartGuard – Cardiovascular Risk Prediction System
Team X — Graduation Project 2025
📌 Overview

HeartGuard is an AI-powered cardiovascular risk prediction system that combines real-time ECG biosignal analysis with clinical features using a multi-input deep learning model.
The system consists of a Mini-Box wearable device, a backend inference pipeline, and a mobile application that provides users with real-time risk estimation and personalized alerts.

🚀 Project Goals

Measure ECG in real-time using a custom hardware device.

Preprocess ECG (filtering, noise removal, R-peak detection).

Extract HRV, morphological, and spectral features.

Build multi-input deep learning models (ECG branch + clinical branch).

Deploy lightweight quantized models on Raspberry Pi.

Create a smooth UI for monitoring and alerts.

Achieve competition-ready end-to-end system.

🧱 System Architecture
[Mini-Box Hardware Device]
        ↓ ECG Stream
[Raspberry Pi → Preprocessing → Local Inference]
        ↓ Risk Score API
       [Backend FastAPI]
        ↓
[Mobile App (Live ECG + Risk Dashboard)]
🛠️ Tech Stack
Hardware

AD8232 / ECG module

Raspberry Pi Zero 2 / 4

ADC (ADS1115)

Custom PCB

3D-printed enclosure

Software

Python, NumPy, SciPy

FastAPI

PyTorch / TensorFlow

ONNX / TFLite

React Native (or Flutter)

SQLite / PostgreSQL
👥 Team Roles

Hardware & Firmware: A

Signal Processing: B

Machine Learning: D + E

Backend: F

Frontend: G

Data Engineering: C

Documentation: shared
