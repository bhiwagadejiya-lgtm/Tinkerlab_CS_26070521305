# LDR Light Sensor Controlled LED Using Arduino UNO

## 1. Project Description
This project uses an LDR (Light Dependent Resistor) sensor to detect surrounding light intensity and automatically control an LED using Arduino UNO.

## 2. Aim
To control an LED automatically based on the light intensity detected by an LDR sensor.

## 3. Components Required
- Arduino UNO Board
- LDR Sensor
- LED
- 220Ω Resistor
- 10kΩ Resistor
- Breadboard
- Jumper Wires

## 4. Software Used
- Arduino IDE
- Arduino Programming Language (C/C++)

## 5. Working
The LDR detects the surrounding light intensity and sends analog values to Arduino UNO. Arduino reads the values using `analogRead()` and switches the LED ON or OFF according to the light level.

## 6. Code
The Arduino source code (`.ino`) is uploaded in this repository.

## 7. Output
The LED automatically turns ON in darkness and OFF in bright light, depending on the programmed threshold value.

## 8. Applications
- Automatic Street Lights
- Smart Lighting Systems
- Home Automation
- Light Detection Systems

## 9. Conclusion
This project helps to understand LDR sensor interfacing, analog input, and automatic LED control using Arduino UNO.
