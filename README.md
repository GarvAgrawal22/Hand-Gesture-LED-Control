# Hand Gesture LED Controller (OpenCV + MediaPipe + Arduino)

A real-time computer vision and hardware integration project that controls 5 individual LEDs using hand gestures captured through a standard webcam.

## Overview
Using Python, **OpenCV**, and **MediaPipe**, the application tracks hand landmarks in real time to detect which fingers are raised. The state of all five fingers is encoded into a 5-bit binary string (`1` for extended, `0` for folded) and transmitted over USB serial communication to an **Arduino**, which switches digital pins **8 through 12** accordingly.

## Tech Stack & Hardware
* **Software:** Python 3, OpenCV (`cv2`), MediaPipe, PySerial
* **Hardware:** Arduino (Uno/Nano/Mega), 5x LEDs, 5x 220Ω Resistors, Breadboard & Jumper Wires

## Circuit Connections
| Finger | Binary Bit | Arduino Digital Pin |
| :--- | :---: | :---: |
| Thumb | Bit 0 | Pin 8 |
| Index | Bit 1 | Pin 9 |
| Middle | Bit 2 | Pin 10 |
| Ring | Bit 3 | Pin 11 |
| Pinky | Bit 4 | Pin 12 |

*(Connect the anode/longer leg of each LED to its respective pin via a 220Ω resistor, and connect all cathodes to Arduino `GND`.)*

## Setup & Installation

### 1. Arduino Setup
1. Open `arduino_cpp_code.ino` in the Arduino IDE.
2. Select your board and COM port under **Tools**.
3. Upload the sketch to your Arduino.

### 2. Python Environment Setup
1. Install the required libraries:
   ```bash
   pip install opencv-python mediapipe pyserial