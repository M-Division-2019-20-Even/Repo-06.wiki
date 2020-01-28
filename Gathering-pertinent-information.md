The idea of using technology for entertainment purposes
is a hit research area in the fields of Robotics. The concept
of using the robots for recreational purposes, besides
educational and research purposes, is gaining attention all
over the world. Different robotics Competitions are
constantly arranged all over the world showing robots
performing different interesting tasks for example, ABU
Robocon, contest to carry out interesting tasks given to
robot Robocup, robot playing football. Such events are
providing not only the entertainment but are also very handy
for technological evolution .
The concept of developing a gaming board is to build
some intelligent system capable of playing carom board
game. Robot manipulator made for this purpose is a two
(d.o.f) degree of freedom PR robot. Two servo motors are
used in the design, one motor to produce the translational
motion along the x-axis while the other produces rotational
motion about z-axis. These motors are DC coreless, rated at
12 V and a no-load speed of 3800 rpm with peak torque 300
mNm. The optical shaft encoder that is mounted on each
motors shaft gives the feedback control to the main
processing unit i.e. a RISC based microcontroller, the Atmel
AtMega16. A Pentium based processor is used for image
processing.
A video camera is used to acquire video and the code has
been developed on assumption of uniform background using
adaptive histogram based edge detection method. A video
camera acquire real time video stream and an algorithm
searches the video for predefined objects to calculate their
location relative to reference axes .
Once the position coordinates with respect to reference
have been calculated, angles for each respective disk are
determined using the algorithm based on the inverse
kinematics. DH-parameters based modeling of the robot is
used to apply inverse kinematics Study of position control is main concern of the
work, so derivation of Jacobian, for velocity control is
beyond the scope of this work  The decision and priority
to pot the disk is based on its proximity to the striker or to
the hole, and then near to home position of the robot
manipulator.
The scaled down robot is developed as a prototype to
implement and prove image processing based control
concepts. To achieve precise, accurate and stable system,
PID control has been implemented on each motor.                              