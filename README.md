Smart Deaf Assistance System
An AI-powered environmental sound recognition and vibration alert device
Team: [Srijaninas 2] | Members: [DIWASH,NIRVAN,ANANDA,PRITESH] | Hackathon: [ ISTS SOS hackathon] | Date: [19 December,2026]
1. Summary
The Smart Deaf Assistance System is a low-cost, portable assistive device that listens to the environment, recognizes important sounds with a machine-learning model running on a microcontroller, and tells the user what happened through distinct vibration patterns. It currently recognizes four important sounds (a person calling, a doorbell, a fire alarm and a vehicle horn) and ignores ordinary background noise.
The whole system runs on the device itself (edge AI). It needs no internet connection, no phone and no cloud service.
2. Problem
Many everyday events are announced by sound only. A deaf or hard-of-hearing person can miss:
•	someone calling their name or trying to get their attention,
•	a visitor ringing the doorbell,
•	a vehicle sounding its horn,
•	a fire alarm.
Missing these causes inconvenience and, in the worst cases, danger. Many existing alert devices only detect that a sound is loud. They cannot tell a doorbell from a horn, so they either alert too often or tell the user nothing about what happened.
3. Our Solution
Our device classifies sounds into categories and maps each category to its own vibration pattern. The user feels the pattern and knows what happened without looking at a screen.
Detected sound	Vibration pattern
Person calling	Two short vibrations
Doorbell / door alarm	Three short vibrations
Fire alarm	Repeated urgent vibrations
Vehicle horn	One long vibration
Background noise	No vibration
What makes it different: it recognizes what the sound is rather than only detecting that there is noise, and it does this offline on a low-cost board.
4. Objectives
1.	Recognize important environmental sounds.
2.	Use machine learning for sound classification.
3.	Convert recognized sounds into distinct vibration alerts.
4.	Reduce false alerts caused by ordinary background noise.
5.	Build an affordable, portable prototype.
6.	Improve awareness and independence for deaf and hard-of-hearing people.
5. How It Works
Sound -> INMP441 microphone -> ESP32 (feature extraction + ML model)
      -> decision logic (confidence, repeat check, cooldown)
      -> TB6612FNG driver -> vibration motor -> user feels the pattern
1.	Capture: the INMP441 digital microphone continuously samples sound at 16 kHz over the I2S interface.
2.	Processing: the ESP32 collects the audio into one-second windows and extracts audio features (MFE).
3.	Classification: an Edge Impulse neural network predicts which of the five classes is present and how confident it is.
4.	Decision: the firmware only raises an alert when the confidence is above a threshold, the same class is detected several times in a row, and the alert is not in its cooldown period.
5.	Feedback: the ESP32 drives the vibration motor through the motor driver with the pattern for that sound.
6. Hardware
Component	Role
ESP32-32X (30-pin DevKit style, Micro-USB)	Main processor: runs the model and controls the motor
INMP441 omnidirectional MEMS microphone (I2S)	Captures environmental sound
TB6612FNG dual motor driver	Lets the ESP32 safely drive the vibration motor
3 V coin vibration motor (10 mm, 85 mA max)	Gives tactile feedback
100 µF electrolytic capacitor	Stabilizes the motor supply and prevents resets
0.1 µF (104) ceramic capacitor	Filters electrical noise
Breadboard and jumper wires	Prototype assembly
Power
The prototype is powered from a laptop USB port (5 V). The ESP32 board’s on-board regulator produces 3.3 V, which powers the microphone, the driver and the motor. The motor is rated for 3 V, so it is connected to the 3.3 V supply and never to 5 V. The total current draw is roughly 150 to 250 mA, which a USB port can supply.
Pin connections
Pin names are the labels printed on our ESP32-32X board (D25 means GPIO 25).
Module pin	ESP32 pin
INMP441 VDD	3V3
INMP441 GND	GND
INMP441 L/R	GND
INMP441 SCK	D26
INMP441 WS	D25
INMP441 SD	D33
TB6612FNG VCC	3V3
TB6612FNG VM	3V3
TB6612FNG GND	GND
TB6612FNG STBY	D23
TB6612FNG AIN1	D19
TB6612FNG AIN2	D21
TB6612FNG PWMA	D18
TB6612FNG AO1 / AO2	Vibration motor
The 100 µF capacitor (stripe side to ground) and the 0.1 µF capacitor are placed across the driver’s VM and GND.
[Insert wiring diagram and photo of the assembled prototype here]
Design notes
•	The microphone is placed away from the motor, because motor vibration travels through the board and appears as noise in the microphone.
•	The firmware ignores audio for a short time after each vibration so that the motor’s own noise cannot trigger a false alert.
7. Machine Learning
The sound model is built with Edge Impulse.
Item	Choice
Classes	background, calling, doorbell, fire_alarm, horn
Audio sample rate	16 kHz
Window size	1000 ms, window increase 500 ms
Feature extraction	Audio MFE (MFCC tried for speech)
Model	Neural network classifier (Keras)
Deployment	Exported as an Arduino library and compiled into the ESP32 firmware
Dataset: [number] minutes per class, recorded and collected at different distances, volumes and background conditions. Real doorbell, fire alarm and horn sounds were used where possible, and the person-calling class uses recordings of several speakers. The train and test sets are kept separate. [Fill in your actual dataset sizes and sources.]
Model results: [Insert accuracy and confusion matrix from Edge Impulse here.]
8. Software and Alert Logic
The firmware has five modules:
1.	Audio acquisition: reads samples from the INMP441 in a background task.
2.	Audio processing: arranges samples into the format the model expects.
3.	Sound classification: runs the Edge Impulse model continuously.
4.	Alert decision: applies the rules below.
5.	Vibration control: plays the vibration pattern without blocking audio capture.
False-alert protection:
•	a confidence threshold (about 80%),
•	two consecutive detections of the same class,
•	a cooldown after each alert (shorter for fire alarms),
•	an ignore window after each vibration.
9. Testing and Results
We test with real recordings and live demonstrations.
Test	Method	Result
Accuracy per class	Play each sound 20 times at 1 m, 3 m and 5 m	[fill in]
False positives	30 minutes in a normal room with no target sounds	[fill in]
Response time	Time from sound start to vibration	[fill in]
Noise robustness	Repeat with a fan or TV running	[fill in]
Pattern consistency	Each class always gives its own pattern	[fill in]
Stability	1 hour continuous run, no resets	[fill in]
[Replace the placeholders with your measured results. Report real numbers, including weak points.]
10. Applications
•	At home: doorbell and people calling.
•	In public places: vehicle horns and other nearby alerts.
•	In schools and campuses: awareness of selected classroom and campus sounds.
•	Emergency awareness: an extra tactile alert when a fire alarm sound is recognized.
11. Limitations
We state these openly:
•	Accuracy depends on the quality and variety of the training data.
•	Similar sounds can sometimes be confused.
•	Heavy background noise can reduce accuracy.
•	One microphone cannot tell the direction of a sound.
•	The 0.8 G coin motor gives a modest vibration that is best felt against the skin.
•	The prototype is currently powered by a laptop and is not yet wearable.
•	It is an assistive alert, not a replacement for certified fire-safety equipment, and it cannot guarantee detection of every emergency.
12. Future Work
•	A wearable wristband or compact body-worn enclosure.
•	Rechargeable battery operation with a suitable step-up power circuit.
•	More sound categories and larger datasets.
•	Adjustable vibration strength and patterns.
•	A mobile app for settings and alert history.
•	Personalized sounds, such as the user’s own name or doorbell.
•	Better noise robustness, and direction detection with multiple microphones.
13. Impact
The device gives a deaf or hard-of-hearing person awareness of important sounds that they would otherwise miss, using hardware that costs little and works offline. It demonstrates how embedded systems, digital audio, machine learning and tactile feedback can be combined to address a real accessibility problem.
14. Conclusion
By combining an ESP32-32X, an INMP441 microphone, a TB6612FNG driver, a coin vibration motor and an Edge Impulse model, the project turns environmental sounds into meaningful touch signals. Its central idea is recognizing different kinds of sounds instead of only detecting loud noise, so that the user knows what happened as well as that something happened.
we are in testing phase.
Now our ml model is being diagonosed.

