# 6-DOF Voice-Controlled Robotic Arm with Vision Integration

![Banner](./6DOF-Banner(1)(1).png)

A 6-DOF robotic arm you control by voice. Offline speech recognition (Vosk) turns commands into actions. A camera with YOLOv8 and HSV color classification finds colored cubes. The arm moves to them using a pixel-to-world calibration.

The repository holds two generations of the project:

| Version | Hardware | Status |
|---------|----------|--------|
| [`V2/`](V2) | PC/laptop running Python, plus an **ESP32 + PCA9685** servo driver over USB serial | **Current**, modular |
| [`V1/`](V1) | **Raspberry Pi 5** driving servos directly through `adafruit_servokit` | Original single-script version |

---

## ✨ Features

- 🗣️ **Offline voice control**: Vosk speech recognition with regex-based command parsing.
- 🧠 **Vision**: YOLOv8 detection, with the cube color (red or blue) classified by HSV masking.
- 📐 **Camera calibration**: a 4-point homography maps pixels to table coordinates in mm.
- 🎯 **Smooth motion**: the ESP32 firmware interpolates toward target angles (1.5° per ~15 ms tick) instead of jumping.
- 💾 **Presets**: save and load named poses by voice, stored in `config.json`.
- 🛑 **Safety stop**: say "stop" to freeze the arm and "resume" to continue.
- 🔊 **Spoken feedback**: text-to-speech (`pyttsx3`) confirms commands and reports errors.
- 🧵 **Threaded**: voice, vision, speech and motion run concurrently, so the camera feed never blocks.
- 🧪 **Simulation mode**: if the ESP32 isn't connected, the app still runs and logs a warning.

---

## 🏗️ Architecture (V2)

```
 Microphone ─▶ VoiceListener (Vosk) ─▶ parse_transcript (regex) ─┐
                                                                 ▼
 Camera ─▶ VisionDetector (YOLOv8 + HSV) ─▶ ArmKinematics ─▶ RoboticArmSystem (main.py)
                                          (pixel→mm→base°)       │            │
                                                                 ▼            ▼
                                                      SerialArmBridge     Speaker (TTS)
                                                                 │  "<b,s,e,wr,wt,g>"
                                                                 ▼
                                                  ESP32 firmware ─▶ PCA9685 ─▶ 6 servos
```

Serial protocol: the PC sends `<base,shoulder,elbow,wrist_rot,wrist_tilt,gripper>\n` with angles from 0 to 180. The ESP32 clamps the values, replies `ACK`, and eases the servos to the new targets.

---

## 📁 Project Structure

```
.
├── Robotic Arm 3D Model v4.stl      # Printable arm model
├── V1/                              # Raspberry Pi version
│   ├── 6DOF-Robotic-Arm.py
│   └── requirements.txt
└── V2/                              # Current version
    ├── main.py                      # Entry point and command dispatch
    ├── config.json                  # Presets + camera calibration
    ├── requirements.txt
    ├── firmware/arm_controller.ino  # ESP32 sketch (PCA9685 servo driver)
    ├── models/                      # Vosk model + yolov8n.pt
    ├── modules/
    │   ├── voice.py                 # Vosk microphone listener
    │   ├── parser.py                # Transcript → (action, params)
    │   ├── vision.py                # YOLOv8 + color classification
    │   ├── kinematics.py            # Homography + base-angle solver
    │   ├── serial_comm.py           # ESP32 serial bridge
    │   └── feedback.py              # Threaded text-to-speech
    ├── test_voice_pipeline.py
    └── test_vision_pipeline.py
```

---

## 🧰 Hardware

**V2**
- 6-DOF arm with hobby servos (print the [STL](Robotic%20Arm%203D%20Model%20v4.stl))
- ESP32 dev board and PCA9685 16-channel PWM driver (I²C address `0x40`)
- A separate 5–6 V supply for the servos (don't power them from the ESP32)
- USB webcam facing the work surface, and a microphone

**V1**: Raspberry Pi 5, USB camera, microphone, and PWM-compatible servos.

Servo channels on the PCA9685, in order: `0` base, `1` shoulder, `2` elbow, `3` wrist rotation, `4` wrist tilt, `5` gripper.

---

## 🚀 Setup (V2)

1. **Clone**
   ```bash
   git clone https://github.com/M4YH3M-DEV/6-DOF-Voice-Controlled-Robotic-Arm.git
   cd 6-DOF-Voice-Controlled-Robotic-Arm/V2
   ```

2. **Install Python dependencies** (Python 3.9+ recommended)
   ```bash
   pip install -r requirements.txt
   ```
   On Linux, PyAudio first needs `sudo apt-get install portaudio19-dev espeak`.

3. **Models**: the Vosk model (`vosk-model-small-en-us-0.15`) and `yolov8n.pt` are expected in `V2/models/`. If either is missing, download it:
   ```bash
   # Vosk
   wget https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip
   unzip vosk-model-small-en-us-0.15.zip -d models/
   ```

4. **Flash the firmware**: open `firmware/arm_controller.ino` in the Arduino IDE and install the *Adafruit PWM Servo Driver* library. Select your ESP32 board and upload. The sketch prints `READY` at 115200 baud when it starts.

5. **Set the serial port**: edit `SERIAL_PORT` in [`main.py`](V2/main.py) (default `"COM3"`; on Linux it's usually `/dev/ttyUSB0`).

6. **Run**
   ```bash
   python main.py
   ```
   Press `q` in the camera window to quit.

> **V1 (Raspberry Pi):** `cd V1 && pip3 install -r requirements.txt && python3 6DOF-Robotic-Arm.py`. It needs the Vosk model in the working directory.

---

## 🎯 Calibration

`config.json` has a `calibration` block with four pixel points (`src_pixels`) and the matching table positions in mm relative to the arm base (`dst_world_mm`). Measure four points on your table, record where the camera sees them, and update both lists. The base angle is derived from the resulting (X, Y), with 90° pointing straight along +Y.

---

## 🔤 Voice Commands

| Say | Action |
|-----|--------|
| `pick up red and put over blue` (also `place`, `on`, `near`) | Pick up one cube and place it on another |
| `rotate red 90 degrees` | Pick up a cube and rotate it with the wrist |
| `save preset <name>` | Save the current pose |
| `load preset <name>` | Move to a saved pose (`home` and `rest` are included) |
| `stop` / `halt` / `pause` / `freeze` | Pause all arm motion |
| `resume` / `continue` / `start` | Resume |
| `exit` / `quit` / `shutdown` | Shut down |

> `place red parallel to blue` is recognized by the parser, but V2 doesn't implement it yet.

Recognized colors are **red** and **blue**. Extend the HSV ranges in `modules/vision.py` for more.

---

## 🧪 Testing

Run the pipeline checks on their own from `V2/`:

```bash
python test_voice_pipeline.py    # microphone → transcript → parsed command
python test_vision_pipeline.py   # camera → YOLO → color/location
```

---

## ⚠️ Safety

- Keep clear of the arm while it moves. Say **"stop"** if anything looks wrong.
- Servo angles are clamped to 0–180° in both software and firmware, but nothing detects collisions or mechanical limits. Verify the preset and motion angles against your own build before running them.
- Pick-and-place poses in `main.py` are fixed values tuned to one arm. Adjust them for your geometry.

---

## 🗺️ Roadmap

- Hand-gesture control
- More colors and shapes
- Real inverse kinematics instead of fixed poses
- Autonomous mode (no voice needed)
- Mobile app for manual override

---

## 👨‍💻 Author

Made by [M4YH3M-DEV](https://github.com/M4YH3M-DEV).

## 📜 License

Licensed under the [Apache License 2.0](LICENSE).
