
# Servo Motor Angles

## Project Description
This project uses an Arduino Uno and a micro servo motor to control angular positions from 0° to 180°. The servo moves to different angles based on the instructions in the Arduino program.

## Objectives
- Learn how to control a servo motor.
- Understand servo angular positions.
- Use the Servo.h library.
- Create a custom servo movement sequence.

## Components
1. Arduino Uno
2. Micro servo motor
3. Jumper wires

## Circuit Connections

| Servo Wire | Arduino Connection |
|---|---|
| V+ (Red) | 5V |
| GND (Brown/Black) | GND |
| PWM (Orange/Yellow) | D9 |

## How It Works
1. The Arduino initializes the servo motor.
2. The servo signal connects to digital pin D9.
3. The servo moves to 0°.
4. It moves to 90° and then 180°.
5. The modified program uses a custom movement sequence.

## Modification Challenge
The servo angles were changed to create a custom movement sequence:

30° → 90° → 150° → 180°

Each position is maintained for one second.

## Expected Test Observations
- Servo moves to 0°.
- Servo moves to 90°.
- Servo moves to 180°.
- Custom angle sequence works.

## Files Included
- diagram.json - Wokwi circuit layout
- sketch.ino - Arduino program
- app.py - Streamlit simulation
- README.md - Project documentation

## How to Run the Streamlit App
1. Install Streamlit using `pip install streamlit`.
2. Open the project folder.
3. Run `streamlit run app.py`.

## Troubleshooting
- Make sure the servo signal connects to D9.
- Check the 5V and GND connections.
- Make sure Servo.h is included.
- Use angles between 0° and 180°.

**Note:** The Streamlit app is a visual simulation only. The Arduino sketch controls the actual servo motor.
