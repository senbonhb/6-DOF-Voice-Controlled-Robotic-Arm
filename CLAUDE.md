# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Layout

`V2/` is the active codebase (PC + ESP32). `V1/` is a legacy single-script Raspberry Pi version (`adafruit_servokit`); leave it alone unless asked. All V2 commands run from inside `V2/`, because model paths (`models/...`) and `config.json` are relative to the working directory.

## Commands (run from `V2/`)

```bash
pip install -r requirements.txt
python main.py                    # full system; press 'q' in the camera window to quit
python test_voice_pipeline.py     # mic -> Vosk -> parser -> TTS, no hardware needed
python test_vision_pipeline.py    # camera -> YOLO -> pixel->mm->base angle printout
```

There is no pytest suite, linter or build step. The two `test_*` files are interactive scripts that need a microphone or camera. The ESP32 firmware (`firmware/arm_controller.ino`) is flashed from the Arduino IDE and needs the Adafruit PWM Servo Driver library.

`main.py` has `SERIAL_PORT = "COM3"` hardcoded. If the ESP32 isn't connected, `connect()` fails and the app runs in "simulation mode": serial writes fail and return False, and nothing crashes.

## Architecture

`RoboticArmSystem` in `main.py` is the orchestrator. Its main loop (on the main thread, since `cv2.imshow` needs it) renders the latest camera frame and polls `VoiceListener.get_transcript(block=False)`. It sends the transcript through `parse_transcript` and then `handle_command`. Pick/place and rotate run on a daemon thread, guarded by the `is_busy` flag. Safety stop sets `paused`, which makes `move_to` skip the move.

Data flow for a motion command:
1. `modules/parser.py`: an ordered dict of regexes, where the first match wins. The order matters, because `stop`/`resume`/`exit` are matched anywhere in the text and come before the multi-word patterns. Returns `(action, params)`, or `"unknown"`.
2. `modules/vision.py`: a background thread runs YOLOv8 on the camera feed. The color (red or blue only) comes from an HSV mask over the detection crop, not from YOLO's class. `get_location(color)` returns the pixel center.
3. `modules/kinematics.py`: a 4-point homography maps pixels to table mm, and `solve_base_angle` turns that into a base servo angle (90° is straight along +Y). There is no real IK. Shoulder, elbow and wrist angles in `execute_pick_and_place` and `execute_rotate` are hard-coded poses. Only the base angle comes from vision.
4. `modules/serial_comm.py`: sends `<base,shoulder,elbow,wrist_rot,wrist_tilt,gripper>\n` (ints clamped to 0–180) and blocks on `readline()` for `ACK`. The joint order is the same in the firmware and in `config.json` presets.
5. Firmware: parses the packet, clamps it, replies `ACK`, and eases each servo toward its target at 1.5° per 15 ms loop. Motion is therefore asynchronous, so `move_to` just `sleep`s `delay_after` instead of waiting for the arm to arrive.

## Gotchas

- `config.json` serves two purposes: `presets` (read and written at runtime by `save preset`) and `calibration` (pixel and mm points). The `calibration` block is **not loaded by `main.py`**. `ArmKinematics` uses its own hardcoded defaults, so editing the JSON has no effect unless you wire in `update_calibration`.
- The parser recognizes a `parallel` action (`place X parallel to Y`), but `handle_command` has no branch for it, so it is silently ignored.
- `save_config` rewrites the whole of `config.json`.
- Models are tracked in git under `V2/models/` (Vosk model and `yolov8n.pt`). Don't regenerate or move them. `VoiceListener` and `VisionDetector` take their paths from `main.py`.
