**1. Motor Selected**

Motor Type: Servo Motor
Controller: ESP32
Control Pin: GPIO 26

Reasons for Selection:

Precise angular position control.
Easy interfacing with ESP32 using PWM.
Low power consumption.
Suitable for small-scale prototype applications.


**2. Motor Operation**

The ESP32 controls the servo motor through PWM signals.
The programmed sequence is:
Step                    Angle

1                        60

2                        90

3                        120

4                        90

Time delay between each movement:

                                  t=1s
Angular displacement per step:

                                  θ=30∘
Angular velocity:

                                  ω=30∘/s
or

                               ω=0.524 rad/s

**3. Motion Analysis**

Since only one servo motor is used, motion occurs about a single rotational axis.

Assuming an arm length L,

X=Lcosθ
Y=Lsinθ
Z=0

because the servo rotates in one plane.


Coordinates
| Step | Servo Angle (°) | Time (s) |
|------|-----------------|----------|
| 1    | 60              | 1        |
| 2    | 90              | 1        |
| 3    | 120             | 1        |
| 4    | 90              | 1        |


If the servo horn length is 10 cm,
| Angle (°) | X/L | Y/L | Z |
|-----------|-----|-----|---|
| 60        | 0.500 | 0.866 | 0 |
| 90        | 0.000 | 1.000 | 0 |
| 120       | -0.500 | 0.866 | 0 |
| 90        | 0.000 | 1.000 | 0 |	


**4. Torque Requirement**

For a load,

                                  T=F×r
where

T = torque,
F = force,
r = arm length.
The selected servo should provide torque greater than the calculated requirement.


**5. Adaptor Selection**
No separate adaptor was used in the prototype. The ESP32 and servo motor were powered through a regulated USB power supply​.

**6. Conclusion**

Servo motor selected for accurate position control.
ESP32 provides PWM control through GPIO 26.
Motion sequence: 60° → 90° → 120° → 90°.
Angular velocity: 30°/s.
Motion represented in the XY plane with no Z-axis displacement.
No external adaptor was required for the prototype.