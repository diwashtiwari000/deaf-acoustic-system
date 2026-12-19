# Smart Deaf Assistance System

> An AI-powered environmental sound recognition and vibration alert device for deaf and hard-of-hearing people.

**Team:** [srijianians 2]  
**Members:** [Diwash Tiwari], [Pritesh Kumar], [Nirvan Chaudhary],[Ananda Pun]  
**Hackathon:** [ISTS CATALYST HACKATHON -2026], [19-20 DEC]  
**Demo video:** [NO DEMO VIDEO TAKEN]

---
---

## Overview 
The Smart Deaf Assistance System listens to the environment, recognizes important sounds with a machine-learning model that runs on a microcontroller, and tells the user what happened through distinct vibration patterns. It works offline, needs no phone or cloud service, and uses low-cost hardware.

## Problem

Many everyday events are announced by sound only. A deaf or hard-of-hearing person can miss someone calling them, a doorbell, a vehicle horn or a fire alarm. Simple alert devices only detect that a sound is loud, so they cannot tell the user what kind of sound it was.

## Solution

Our device classifies sounds into categories and gives each category its own vibration pattern, so the user can understand the event through touch without looking at a screen.

| Detected sound | Vibration pattern |
|---|---|
| Person calling | Two short vibrations |
| Doorbell / door alarm | Three short vibrations |
| Fire alarm | Repeated urgent vibrations |
| Vehicle horn | One long vibration |
| Background noise | No vibration |
 SYSTEM ARCHITECTURE---
 
flowchart TD
    S["Environmental sound<br/>person calling, doorbell,<br/>fire alarm, vehicle horn"] --> MIC["INMP441 microphone<br/>I2S, 16 kHz"]
    PWR["Laptop USB 5 V"] --> ESP

    subgraph ESP["ESP32-32X (3.3 V from on-board regulator)"]
        CAP["Audio capture<br/>background task"] --> FEAT["Feature extraction<br/>MFE, 1 s windows"]
        FEAT --> NN["Edge Impulse<br/>neural network classifier"]
        NN --> DEC["Alert decision<br/>confidence threshold,<br/>repeat check, cooldown"]
        DEC --> VIB["Vibration control<br/>pattern generator"]
        VIB -. "ignore window<br/>after vibration" .-> CAP
    end

    MIC --> CAP
    VIB --> DRV["TB6612FNG<br/>motor driver"]
    DRV --> MOT["3 V coin vibration motor"]
    MOT --> USER["User feels the<br/>vibration pattern"]
---

## Features

- Recognizes multiple sound categories using machine learning (edge AI).
- Runs fully on the device with no internet needed.
- Different vibration patterns for different sounds.
- False-alert protection: confidence threshold, repeated-detection check and cooldown.
- Ignores the motor's own vibration noise after each alert.
- Low-cost and portable hardware.

## How It Works

```
Sound -> INMP441 microphone -> ESP32 (features + ML model)
      -> decision logic (confidence, repeat check, cooldown)
      -> TB6612FNG driver -> vibration motor -> user feels the pattern
```

1. The INMP441 microphone samples sound at 16 kHz over I2S.
2. The ESP32 collects one-second windows and extracts audio features (MFE).
3. An Edge Impulse neural network predicts which of the five classes is present.
4. The firmware raises an alert only if the confidence is high enough, the same class is detected twice in a row, and the alert is not in cooldown.
5. The motor is driven through the TB6612FNG with the pattern for that sound.

## Hardware

| Component | Role |
|---|---|
| ESP32-32X (30-pin DevKit style, Micro-USB) | Main processor |
| INMP441 MEMS microphone (I2S) | Sound capture |
| TB6612FNG dual motor driver | Drives the vibration motor |
| 3 V coin vibration motor (10 mm, 85 mA max) | Tactile feedback |
| 2 x 100 uF electrolytic capacitor (50 V) | Supply smoothing near the driver and microphone |
| Breadboard and jumper wires | Prototype assembly |

**Power:** laptop USB (5 V) OR Powerbank . The ESP32's on-board regulator provides 3.3 V for the microphone, driver and motor. The motor is never connected to 5 V.

## Circuit and Wiring

Pin names are the labels printed on the ESP32-32X board (D25 means GPIO 25).

| Module pin | ESP32 pin |
|---|---|
| INMP441 VDD | 3V3 |
| INMP441 GND | GND |
| INMP441 L/R | GND |
| INMP441 SCK | D26 |
| INMP441 WS | D25 |
| INMP441 SD | D33 |
| TB6612FNG VCC | 3V3 |
| TB6612FNG VM | 3V3 |
| TB6612FNG GND | GND |
| TB6612FNG STBY | D23 |
| TB6612FNG AIN1 | D19 |
| TB6612FNG AIN2 | D21 |
| TB6612FNG PWMA | D18 |
| TB6612FNG AO1 / AO2 | Vibration motor |

Notes:

- The ESP32 is placed in the breadboard. The microphone, driver and motor connect with jumper wires to the free hole beside each ESP32 pin and to the power rails.
- Put a 100 uF capacitor across the power rails near the driver, and another near the microphone. The stripe (short leg) goes to the GND rail.
- Keep the microphone away from the motor.

Full bill of materials and wiring table: [`hardware/`](hardware/)

![Wiring diagram](hardware/wiring-diagram.png)  
![Prototype photo](hardware/prototype.jpg)

| Item | Choice |
|---|---|
| Classes | `background`, `calling`, `doorbell`, `fire_alarm`, `horn` |
| Sample rate | 16 kHz |
| Window | 1000 ms, increase 500 ms |
| Features | Audio (MFE) |
| Model | Neural network classifier (Keras) |
| Deployment | Arduino library |

## Software Setup

1. Install the Arduino IDE.
2. Install the **ESP32 board package version 2.0.17** (Boards Manager) and select **ESP32 Dev Module**.
3. Install the Edge Impulse Arduino library: `Sketch > Include Library > Add .ZIP Library` and choose the exported model ZIP from `src/model/`.
4. Open `src/firmware/smart_deaf_assist/smart_deaf_assist.ino` and replace `YOUR_PROJECT_inferencing.h` with the header name of your exported library.
5. Connect the ESP32 with a data-capable Micro-USB cable and upload.
6. Open the Serial Monitor at **115200** baud.

Optional Python tools (serial logger and test-sound player) need Python 3:

```
pip install -r requirements.txt
```

## Usage

1. Power the board from the laptop's USB port.
2. Wait for `Listening...` in the Serial Monitor.
3. Play or make one of the target sounds near the microphone.
4. Feel the vibration pattern and compare it with the table above.

The Serial Monitor prints the current label and confidence, and `ALERT: <label>` when an alert fires.

## Tuning

| Setting | Default | Change it when |
|---|---|---|
| `CONF_THRESHOLD` | 0.80 | Raise it for fewer false alerts, lower it for fewer missed detections |
| `CONSEC_REQUIRED` | 2 | Raise it to 3 if false alerts continue |
| `COOLDOWN_MS` | 4000 | Increase it if alerts repeat too often |
| `MIC_SHIFT` | 14 | Lower it if the microphone is too quiet, raise it if the signal clips |

## Testing and Results

| Test | Method | Result |
|---|---|---|
| Accuracy per class | Each sound played 20 times at 1 m, 3 m and 5 m | [fill in] |
| False positives | 30 minutes with no target sounds | [fill in] |
| Response time | Sound start to vibration | [fill in] |
| Noise robustness | Repeat with a fan or TV | [fill in] |
| Pattern consistency | Each class gives its own pattern | [fill in] |
| Stability | 1 hour continuous run | [fill in] |

Edge Impulse model accuracy: [fill in]  
Confusion matrix: [insert image]

## Limitations

- Accuracy depends on the quality and variety of the training data.
- Similar sounds can sometimes be confused.
- Heavy background noise reduces accuracy.
- One microphone cannot tell the direction of a sound.
- The 0.8 G coin motor gives a modest vibration, best felt against the skin.
- The prototype is laptop powered and not yet wearable.
- This is an assistive alert device. It does **not** replace certified fire-safety equipment and cannot guarantee detection of every emergency.

## Future Work

- Wearable wristband or compact enclosure.
- Rechargeable battery operation with a suitable step-up power circuit.
- More sound categories and larger datasets.
- Adjustable vibration strength and patterns.
- Mobile app for settings and alert history.
- Personalized sound recognition.
- Better noise robustness and direction detection with multiple microphones.

## Team

| Name | Role |
|---|---|
| [Diwash Tiwari] | [Model trainer, Code Verifier] |
| [Pritesh Kumar] | [Hardware assembler, Github manager] |
| [Nirvan Chaudhari] | [Hardware assembler , code verifier , ] |
| [Ananda Pun ] | [Idea Initiater, Helper] |
----
## License

[Choose a license, for example MIT, and add a LICENSE file.]

## Acknowledgements
- Public sound libraries used for training data: [list sources and licenses].
- project complete
