===== Page 1 =====



# SS. CYRIL AND METHODIUS UNIVERSITY - SKOPJE
# FACULTY OF ELECTRICAL ENGINEERING AND INFORMATION TECHNOLOGIES



- PROJECT WORK -

for the course

# PRACTICUM IN ENGINEERING TOOLS

Topic:

# Ultrasonic Sensor with RGB Diode Connected to Arduino

Mentor:                  Prepared by:

Prof. Dr. Mare Srbinovska        Pavel Nanevski 170/2024
                        	 Hristijan Nikovski 118/2024

Skopje, May 2025

===== Page 2 =====

3 4 5 6 6 7 7 9 9 10 11 11 12 12

===== Page 3 =====

## Abstract

This project aims to develop an automated distance measurement system using the Arduino platform, an ultrasonic sensor, and visual signaling. The system combines hardware components (Arduino UNO R3, HC-SR04 sensor, and RGB LED diode) with software control via Simulink to provide precise measurement, visualization, and real-time interaction.

The key features of the system include:

- Distance measurement with a range from 2 cm to 4 m and an accuracy of 3 mm
- Real-time numerical and graphical data visualization
- Intuitive visual signaling through an RGB LED diode, where the color changes progressively from red (close) to blue (far)
- Possibility for automatic shutdown when a set threshold is exceeded (bonus feature)

The project demonstrates the integration of hardware and software, showcasing how Simulink can be used for rapid prototyping and control of physical systems. Additionally, the system offers potential for expansion with additional sensors and functionalities.

Keywords: Arduino, Simulink, ultrasonic sensor, RGB LED, distance measurement, visualization, automation.

===== Page 4 =====

## Introduction

The project was an interesting and intuitive way through which we gained a brief and easy introduction to how signals work, how they are processed, how they can be manipulated, etc. Unfortunately, during the execution of the project, the MatLab servers were down, and we did not have access to the library that allows us to simulate the Arduino parts in MatLab (the output pins, the ultrasonic sensor, the port to the Arduino itself). Due to this obstacle, we replaced the Arduino components in MatLab with components we had access to that function in a similar way.

The ultrasonic sensor: We replaced it with a constant that can be controlled via a slider in order to send the initial signal that indicates the distance from the sensor.



<center>The output pins: With a display that can indicate the voltage received by the pin/diode.</center>

===== Page 5 =====

## Subsystem Explanation

The complete system consists of 4 subsystems that are repeated several times.

1. Percent Raised
2. Percent Lowered
3. Inbetween
4. Multiplexer

===== Page 6 =====

The "Percent Raised" subsystem receives four input values: signal, lower limit, upper limit, and multiplier.

This subsystem calculates the position of the signal within the given interval and returns its percentage as a decimal value between 0 and 1. If the signal is outside the interval, the value is clamped to 0 (below the lower limit) or 1 (above the upper limit).

Then, the obtained percentage is multiplied by the multiplier, and the result is returned as the output value.

It is used to determine how much the diode will light up in relation to the signal strength.

Example:

• If the signal is 15, the lower limit is 10, the upper limit is 20, and the multiplier is 225, the output will be 112.5 (50% of the interval * 225).

Percent Lowered



It works on the same principle as Percent Raised, except that the percentage is subtracted from 1 before being multiplied, in order to obtain the lower bound for the signal we are looking for.

===== Page 7 =====



<center>Simple if/else logic where the signal is checked to see if it is greater than or less than two constants, and it is needed to determine in which range the object's distance falls.</center>

## Multiplexer

===== Page 8 =====

Multiplexer – a digital device that allows selecting one of several input signals and redirecting it to a single output.

1. Inputs (Signals 1-6) – Each of these signals (Signal 1 to Signal 6) is a potential output, but the multiplexer will only transmit the signal whose corresponding Permission line is active.

2. Control lines (Permission 1-6) – These lines decide which signal will be transmitted. Typically, only one Permission line is active (e.g., logic "1"), while the others are inactive (logic "0").

    o If Permission 1 is active, the output will be Signal 1.
    o If Permission 2 is active, the output will be Signal 2, etc.

3. Output – The multiplexer has one output that carries the value of the selected signal.

Output = (Signal1 × Permission1) + (Signal2 × Permission2) + ... + (Signal6 × Permission6)

Example:

• If Permission 3 = 1, and all other Permission lines are "0", then the output will be Signal 3.

===== Page 9 =====

## The Complete System

First part



<center>The signal from the sensor, amplified to obtain the value in cm, is sent to 6 logical checks to determine which range it belongs to.</center>

The ranges are:

1. 50 – ∞
2. 40 – 50
3. 30 – 40
4. 20 – 30
5. 10 – 20
6. 0 – 10

If the signal is outside the range, the Inbetween block sends a signal with a value of 0, while if it is within the range, it sends a signal with a value of 1.

It is converted from boolean to an integer using int32.

===== Page 10 =====



<center>Each permission input in the multiplexer is connected to one of the six range checkers.</center>

All signals in the multiplexer are 0 except for signal 5 and 6, which means that the diode will only light up when range 5 or 6 is activated.

If the distance is from 0 – 10, the diode will light up in one color, slowly fading in and out.

If it is from 10 – 20, the diode will light up as much as the proximity value of the object is close to the boundary.

The output is multiplied by int32.

===== Page 11 =====



<center>It works on the same principle as Multiplexer 1. In order for the colors to blend from one diode to another as a gradient, diode number 2 receives the remaining percentage of the lighting of diode number 1. In range 4, it fades in and out again. In range 3, it lights constantly.</center>

<center>Multiplexer 3</center>



<center>Works on the same principle as Multiplexer 1</center>

===== Page 12 =====

## Conclusion

Arduino represents a powerful and accessible platform for microcontrollers, ideal for beginners, yet simultaneously capable of various real-world applications. In this specific example, it is used for distance measurement and controlling an RGB diode, but its possibilities are much broader — from controlling sensors and electric motors to automating lighting and other devices.

Key advantages of Arduino are its ease of programming, versatility of application, and affordability, making it a popular choice among enthusiasts, educational projects, and industrial solutions. This platform opens doors to the world of electronics and robotics, offering a practical foundation for learning and innovation.

## References

Presentations from the course Practicum in Engineering Tools:

1. Problem Definition and Solution Design
2. Basics of Programming in Python
3. Introduction to Arduino
4. Adding Libraries and Serial Monitor
5. Introduction to MATLAB
6. Simulink
