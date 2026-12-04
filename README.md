Smart Waste Management System

Project Description

The Smart Waste Management System is an IoT-based project that monitors the waste level inside a dustbin using an ultrasonic sensor. It helps identify when a dustbin is full and supports efficient waste collection.

Technologies Used

- Arduino
- Ultrasonic Sensor
- Arduino IDE
- Embedded C/C++

Features

- Waste level monitoring
- Detection of dustbin fill level
- Identification of full dustbins
- Helps prevent dustbin overflow
- Supports efficient waste collection

Working

The ultrasonic sensor measures the distance between the sensor and the waste inside the dustbin. The Arduino processes the sensor readings and checks whether the dustbin is full. If the measured distance is less than 10 cm, the system displays "Dustbin is FULL" in the Serial Monitor.

Execution Instructions

1. Install Arduino IDE.
2. Connect the ultrasonic sensor to Arduino.
3. Connect the trigger pin to digital pin 9.
4. Connect the echo pin to digital pin 10.
5. Upload the source code to Arduino.
6. Open the Serial Monitor and set the baud rate to 9600.
7. Observe the waste distance and dustbin status.

Conclusion

This project demonstrates a simple IoT-based approach to waste level monitoring and helps improve waste collection efficiency.
\nUpdated for Git activity
nAdded feature update
