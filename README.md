# Camera-Based Braille Reader

A prototype that photographs printed text and renders it as raised Braille, built as a low-cost alternative to refreshable Braille displays, which start at around a lakh of rupees.

## How it works

The system runs as a chain across three devices:

1. **ESP32-CAM** hosts a photo endpoint over WiFi and captures an image of the printed text.
2. **Python host** downloads that image over HTTP, runs OCR on it, and sends the recognised text out over a serial port.
3. **Arduino Nano** receives the text and, for each character, drives three servos to the positions encoding that letter.

## The mechanism

A Braille cell has six dots, which would normally need six actuators. This design uses **three rotating cylinders instead**, each carrying four two-dot patterns. One cylinder covers one row of the cell, so three motors do the work of six.

Each cylinder has four addressable positions, giving 4³ = 64 combinations, which is enough to cover the alphabet. Every letter is stored in `ocr_actuation.ino` as a triple of servo angles following the standard Braille encoding.

## Repository contents

| File | Runs on | Purpose |
|---|---|---|
| `espcam_ocr.py` | Host computer | Fetches the image, runs OCR, sends the text over serial |
| `esp32.ino` | ESP32 | Serial echo, used to verify the link |
| `ocr_actuation.ino` | Arduino Nano | Maps each character to three servo positions and drives them |

## Hardware

- ESP32-CAM module
- Arduino Nano
- 3 x servo motors (signal pins 3, 5, 9)
- 3 x rotating cylinders, four two-dot patterns each
- Housing and cylinders modelled in Fusion 360

## Setup

**Dependencies**

```bash
pip install requests opencv-python easyocr pyserial
```

Arduino IDE with the `Servo` library for the Nano sketch.

**Configuration**

Edit the top of `espcam_ocr.py`:

```python
esp_cam_ip  = "192.168.0.245"          # ESP32-CAM address on your network
serial_port = "/dev/cu.usbserial-10"   # your board's port
```

Both are hardcoded and will differ on your setup. On Windows the port looks like `COM3`; on Linux, `/dev/ttyUSB0`.

**Running**

1. Power the ESP32-CAM and note the IP it reports over serial.
2. Flash `ocr_actuation.ino` to the Nano.
3. Run `python espcam_ocr.py`.

The script prints each detected string with its OCR confidence, then echoes back what the board received.

## Servo positions

The four stops are 45 degrees apart. `Servo::write()` takes whole degrees, so they are declared as integers (22, 67, 112, 157). For exact half-degree stops, `writeMicroseconds()` can be used instead, with 1125, 1375, 1625 and 1875 microseconds corresponding to 22.5, 67.5, 112.5 and 157.5 degrees on a standard servo.

## Current limitations

- **Character coverage is partial.** `handleCharacter()` handles `A`-`Z` and lowercase `a`-`d` only. Any other lowercase letter, digit, space or punctuation is silently ignored, so mixed-case OCR output will drop characters.
- **`F` is named `MoveF()`** because `F()` collides with the Arduino `F()` flash-string macro.
- **No inter-character delay.** Servos are commanded in a tight loop over the string, so the mechanism may not settle between letters.
- **IP and serial port are hardcoded** rather than read from a config file or command-line arguments.
