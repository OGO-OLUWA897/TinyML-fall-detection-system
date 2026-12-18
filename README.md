# TinyML Fall Detection System

A wearable fall-detection system that runs machine-learning inference **on the device** — no cloud connection needed. Built with an Arduino Nano 33 BLE Sense and Edge Impulse.

## How It Works

1. The board's accelerometer and gyroscope continuously sample motion data.
2. A TinyML model trained in Edge Impulse classifies movement patterns in real time.
3. When a fall pattern is detected, the device flags it immediately, enabling a fast response for elderly or at-risk wearers.

## Features

- Real-time, on-device fall detection
- Accelerometer + gyroscope sensor fusion
- Low-power wearable design
- Model exported as a C++ inferencing library from Edge Impulse

## Tech Stack

- Arduino Nano 33 BLE Sense
- Edge Impulse (model training and deployment)
- TinyML / C++
- Arduino IDE

## Project Structure

```text
TinyML-fall-detection-system/
├── nano_ble33_sense_accelerometer.ino   # Main Arduino sketch
├── Fall_Detection_inferencing.h         # Edge Impulse inferencing library
├── model_metadata.h                     # Model metadata
├── model_variables.h                    # Trained model parameters
└── ei-fall-detection-arduino-*.zip      # Edge Impulse Arduino library export
```

## Getting Started

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) and the Arduino Mbed OS Nano Boards package.
2. Add the Edge Impulse library: **Sketch → Include Library → Add .ZIP Library**, and select the included `.zip` file.
3. Open `nano_ble33_sense_accelerometer.ino`, select **Arduino Nano 33 BLE Sense** as the board, and upload.
4. Open the Serial Monitor to see live classification results.

## Author

**Kolipe Ogo-Oluwa Emmanuel** — [GitHub](https://github.com/OGO-OLUWA897)
