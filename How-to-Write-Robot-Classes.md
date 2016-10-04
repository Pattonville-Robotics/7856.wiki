# Overview
The various mechanisms of the robot are each represented as a separate class. Typically, mechanisms on the hardware side utilize either a motor or a servo. We can do the same thing in code, depending on which is used for the mechanism. Each mechanism has its own methods that perform a certain function. These robot classes can then be created as objects in the OpModes, which can carry out those methods.

# DCMotor
A DCMotor is more powerful than a servo, but is not as precise.

# Servo
A Servo is more precise than a DCMotor, but not as powerful.