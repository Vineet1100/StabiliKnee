# StabiliKnee

**One of our teammates kept dislocating his knee. Regular braces just sit there. We wanted one that reacts.**

StabiliKnee is a knee brace that watches how your knee is moving and tightens itself the moment a movement starts to look dangerous. We built it at MakeUofT, Canada's largest hardware hackathon, around a gyroscope, a flex sensor, a servo and a tiny neural network small enough to run on an Arduino Uno.

## At a glance

| | |
|---|---|
| **Field** | Embedded systems, wearable health tech, TinyML |
| **Languages** | C++ (Arduino), Python |
| **Firmware libraries** | Wire (I2C), Servo |
| **Python libraries** | scikit-learn (MLPClassifier), pyserial, google-genai (Gemini API) |
| **Hardware** | Arduino Uno R3, ITG-3200 3-axis gyroscope (ATAVRSBIN1), flex sensor, SG90 servo, 10kΩ resistor |

## How it works

Every 20 ms the Arduino reads the gyroscope and the flex sensor and works out three things: how fast the knee is rotating, how sharply that speed is changing (jerk) and how far the knee is bent. A small neural network turns those into a risk score. Above 0.5, the servo pulls the brace tight and holds it until the knee has been calm for a full second.

Until a model has been trained, the brace falls back to a plain rule: tighten when smoothed rotation goes past 80°/s, release once it drops below 25°/s. Using two thresholds stops the brace from flickering on and off near the limit.

## Training data, with help from Gemini

You can't safely act out a risky knee twist dozens of times to collect data. So `extension/make_synthetic.py` uses the Gemini API to generate extra normal and risky movement sessions, which are mixed with real recordings for training. The model is only ever tested on real recordings it hasn't seen.

The hidden layer has 6 neurons, which is what fits in the Uno's 2 KB of RAM. `extension/train_model.py` trains it and writes the weights straight into `stabiliknee/model.h` for the firmware.

```bash
cd extension
pip install -r requirements.txt
python log_serial.py        # record real sessions from the brace over USB
python make_synthetic.py    # generate synthetic sessions (needs a Gemini API key in your environment)
python train_model.py       # train, test on real data, export model.h
python evaluate.py          # compare the model against the plain threshold
```

Then open `stabiliknee/stabiliknee.ino` in the Arduino IDE and upload it.

## What fought us

The gyroscope was the hard part. We didn't have the board it was designed to plug into, so we read through the board and IMU specs to work out which pins we actually needed. The sensor is also about 15 years old, and the register addresses it reported back kept tripping us up. We got there through datasheets, videos and a lot of testing.

The part we're proudest of is how fast the servo responds once the gyro is working. Dislocations happen in an instant, so a slow brace is a useless brace.

## What's next

- **Power.** One 9V battery can't run all the sensors and the servo, so the brace is still tethered to a laptop.
- **Size.** A smaller breadboard to make the whole thing more compact.

## A note on this repo

The original training files were lost after the hackathon, so the training pipeline in `extension/` was rebuilt in November 2026. A fresh run will produce its own accuracy numbers.
