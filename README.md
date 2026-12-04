# 🎬 RATHINAMO OLED ANIMATION

> A monochrome OLED animation project powered by Arduino and an SSD1306 display, featuring 150 custom bitmap frames.

## 📌 Project Overview

RATHINAMO OLED Animation is an embedded display project that brings a custom animation to life using a 128×64 SSD1306 monochrome OLED display.

The project uses **150 individual bitmap frames** stored in program memory (PROGMEM). Arduino displays these frames sequentially to create a continuous looping animation.

With a frame interval of 124 milliseconds, the animation runs at approximately 8 frames per second.

## ✨ Features

- 150 custom monochrome bitmap frames
- 128×64 OLED display resolution
- Continuous looping animation
- 124 ms frame interval
- Approximately 8 FPS playback
- I2C communication
- Bitmap storage using PROGMEM
- Automatic frame sequencing
- Compact Arduino-based implementation

## 🛠️ Hardware Requirements

| Component | Description |
|---|---|
| Microcontroller | Arduino Uno or compatible board |
| OLED Display | SSD1306 |
| Display Resolution | 128×64 pixels |
| Communication | I2C |
| Jumper Wires | For connections |
| USB Cable | Programming and power |

## 🔌 Circuit Connections

Connect the SSD1306 OLED display to the Arduino using I2C communication.

| OLED Pin | Arduino Uno |
|---|---|
| VCC | 5V (if supported by the module) |
| GND | GND |
| SDA | A4 |
| SCL | A5 |

**I2C Address:** `0x3C`

Refer to `circuit.png` for the circuit diagram.

*Check your OLED module's voltage requirements before connecting it.*

## 📚 Software Requirements

- Arduino IDE
- Adafruit GFX Library
- Adafruit SSD1306 Library
- Wire Library

## ⚙️ Working Principle

1. Arduino initializes the SSD1306 OLED display through I2C.
2. The program stores 150 bitmap frames in flash memory using PROGMEM.
3. Each frame is selected from the frame array.
4. The selected bitmap is rendered on the 128×64 OLED display.
5. A 124 ms interval controls the animation speed.
6. After displaying the final frame, the program returns to the first frame.
7. The process repeats continuously.

## 🚀 Getting Started

1. Clone or download this repository.
2. Install the required Arduino libraries.
3. Connect the OLED display to the Arduino using the circuit diagram.
4. Open `rathinamo_oledanimation.ino` in Arduino IDE.
5. Select your Arduino board and the correct COM port.
6. Upload the sketch.
7. Enjoy the animation on your OLED display!

## 📂 Repository Structure

```text
rathinamo_oledanimation/
│
├── rathinamo_oledanimation.ino
├── circuit.png
├── README.md
└── LICENSE
```

## 🧰 Technologies Used

- Arduino C++
- Arduino IDE
- SSD1306 OLED Display
- Adafruit GFX Library
- Adafruit SSD1306 Library
- I2C Communication
- Bitmap Graphics
- PROGMEM

## 🎯 Project Objective

To explore embedded systems and OLED display programming by converting a sequence of custom bitmap images into a continuous animation using an Arduino microcontroller.

## 📜 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

**Developed with ❤️ using Arduino and OLED technology.**
