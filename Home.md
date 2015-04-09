## Welcome to the KeyboardReader wiki!

### Background

In building a tracked vehicle with two motors, logic is needed to translate a desired movement (forward, turn left ...) into physical values for the left and right motors to achieve this goal. This method of movement control is also know as **Skid Steering**

### Python Implementation

_Logical input actions_

These pre-defined values can be mapped to a keyboard or other suitable input device

* STOP
* FORWARD
* BACK
* LEFT
* RIGHT

_Logical output motor control_

To make this as generic as possible, the skid_steering.InputHandler code makes a few assumptions:-

* There are two logical motors to control.
* The logical motors can run in both directions.
* A negative value indicates a different rotation direction than a positive value.
* A larger number (positive or negative) makes the logical motor run faster in the relevant direction.
* A value of 0 will always stop the motor.
* There are five logical input actions

