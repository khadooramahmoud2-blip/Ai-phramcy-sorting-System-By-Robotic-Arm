# 🤖 Medicine Sorting Robot

> MobileNetV2 + TFLite + Raspberry Pi 4 + Arduino  
> Classifies medicine from camera images and sorts them with a robotic arm.

---

## Project Structure

```
medicine_robot/
├── config.py                  # Central configuration (edit this first)
├── train.py                   # PC/Laptop – training pipeline
├── infer.py                   # Raspberry Pi – TFLite inference + serial
├── voice_controller.py        # Raspberry Pi – voice-activated pipeline
├── serial_controller.ipynb    # Raspberry Pi / PC – serial communication tests
├── requirements.txt           # PC/Laptop dependencies
├── requirements-pi.txt        # Raspberry Pi runtime dependencies
│
├── dataset/
│   ├── train/  {ketofan, brufen, cataflam, ambezim, trimed_flu}/
│   ├── val/    {ketofan, brufen, cataflam, ambezim, trimed_flu}/
│   └── test/   {ketofan, brufen, cataflam, ambezim, trimed_flu}/
│
└── models/                    # Created automatically during training
    ├── medicine_model.keras
    ├── medicine_model.tflite
    ├── labels.json
    └── training_curves.png
```

---

## Quick Start

### Step 1 – Edit config.py

```python
SERIAL_PORT = "/dev/ttyUSB0"   # Raspberry Pi
# SERIAL_PORT = "COM3"         # Windows (testing)
CONFIDENCE_THRESHOLD = 0.80
```

---

### Step 2 – Train on PC / Laptop

**Install dependencies:**

```bash
pip install -r requirements.txt
```

**Run training:**

```bash
python train.py
```

Training runs in two phases:
1. **Head training** – MobileNetV2 base frozen, only top layers trained
2. **Fine-tuning** – Last 30 base layers unfrozen, low learning rate

Outputs saved to `models/`:
- `medicine_model.keras` – best checkpoint
- `medicine_model.tflite` – quantized, Pi-ready model (~3–5 MB)
- `labels.json` – class index map
- `training_curves.png` – accuracy/loss plots

---

### Step 3 – Deploy on Raspberry Pi 4

**Copy project files to Pi:**

```bash
scp -r medicine_robot/ pi@<PI_IP>:~/medicine_robot/
```

**Install TFLite runtime on Pi:**

```bash
# Python 3.9 on Pi OS (Bullseye/Bookworm)
pip install tflite-runtime
# If above fails, use the official wheel:
pip install https://github.com/google-coral/pycoral/releases/download/v2.0.0/tflite_runtime-2.5.0.post1-cp39-cp39-linux_aarch64.whl
```

**Install Pi runtime dependencies:**

```bash
pip install -r requirements-pi.txt

# PyAudio needs portaudio first:
sudo apt-get install -y portaudio19-dev python3-pyaudio
pip install PyAudio
```

---

### Step 4 – Run on Raspberry Pi

#### Option A – Manual (keyboard-triggered)

```bash
python infer.py
# Press ENTER to capture and classify
```

#### Option B – Voice activated

```bash
python voice_controller.py
```

**Voice flow:**

```
Robot: "Say robot to activate"
User:  "robot"
Robot: "Say scan or take photo"
User:  "scan"
Robot: (captures image, classifies)
Robot: "Medicine detected: Ketofan. Confidence 94 percent."
```

#### Option C – Jupyter notebook (serial tests)

```bash
jupyter notebook serial_controller.ipynb
```

---

## Serial Protocol (Arduino)

| Command | Medicine   | Action                   |
|---------|------------|--------------------------|
| `K\n`   | Ketofan    | Move arm to bin 1        |
| `B\n`   | Brufen     | Move arm to bin 2        |
| `C\n`   | Cataflam   | Move arm to bin 3        |
| `A\n`   | Ambezim    | Move arm to bin 4        |
| `T\n`   | Trimed Flu | Move arm to bin 5        |
| `H\n`   | —          | Return arm to home       |
| `R\n`   | —          | Emergency stop / reset   |

**Arduino sketch must:**
- Read serial at 9600 baud
- Parse single-char commands terminated by `\n`
- Optionally respond with status string

---

## Arduino Sketch Template

```cpp
#include <Servo.h>

Servo arm;
const int ARM_PIN = 9;

// Bin positions (degrees) – calibrate for your setup
const int POSITIONS[] = {0, 45, 90, 135, 180};  // bins 1-5
const int HOME = 0;

void setup() {
  Serial.begin(9600);
  arm.attach(ARM_PIN);
  arm.write(HOME);
  Serial.println("READY");
}

void loop() {
  if (Serial.available()) {
    char cmd = Serial.read();
    // Flush newline
    while (Serial.available()) Serial.read();

    switch (cmd) {
      case 'K': arm.write(POSITIONS[0]); Serial.println("OK:K"); break;
      case 'B': arm.write(POSITIONS[1]); Serial.println("OK:B"); break;
      case 'C': arm.write(POSITIONS[2]); Serial.println("OK:C"); break;
      case 'A': arm.write(POSITIONS[3]); Serial.println("OK:A"); break;
      case 'T': arm.write(POSITIONS[4]); Serial.println("OK:T"); break;
      case 'H': arm.write(HOME);         Serial.println("OK:H"); break;
      case 'R': arm.write(HOME);         Serial.println("OK:R"); break;
    }
    delay(500);
  }
}
```

---

## Model Details

| Property         | Value                            |
|------------------|----------------------------------|
| Architecture     | MobileNetV2 (ImageNet pretrained)|
| Input size       | 224 × 224 × 3                   |
| Classes          | 5 medicines                      |
| Export format    | TFLite (dynamic-range quantized) |
| Approx model size| ~3–5 MB                          |
| Pi inference time| ~80–150 ms per image             |
| Threads          | 4 (Pi 4 optimized)               |

---

## Hardware Requirements

| Component           | Spec                          |
|---------------------|-------------------------------|
| Raspberry Pi        | Pi 4 (2 GB+ RAM recommended)  |
| Camera              | Pi Camera v2 or USB webcam    |
| Arduino             | Uno / Mega / Nano             |
| Servo / Stepper     | For robotic arm               |
| USB cable           | Pi ↔ Arduino serial           |
| Microphone          | USB or 3.5 mm (voice control) |
| Speaker             | 3.5 mm or USB (TTS output)    |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `No module named tflite_runtime` | Use the Pi-specific wheel (see Step 3) |
| Camera capture failed | Check `cam_index` (try 0 or 1), run `v4l2-ctl --list-devices` |
| Serial port denied | Run `sudo chmod 666 /dev/ttyUSB0` or add user to `dialout` group |
| Low confidence always | Add more training data or lower `CONFIDENCE_THRESHOLD` |
| PyAudio install fails | `sudo apt-get install portaudio19-dev` first |
| pyttsx3 no audio | Install `espeak`: `sudo apt-get install espeak` |

---

## License

MIT – free to use for academic and personal robotics projects.
