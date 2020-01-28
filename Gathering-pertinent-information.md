
























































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
The concept of developing a gaming board is to build some intelligent system capable of playing carom board game. Robot manipulator made for this purpose is a two (d.o.f) degree of freedom PR robot. Two servo motors are used in the design, one motor to produce the translational motion along the x-axis while the other produces rotational motion about z-axis. These motors are DC coreless, rated at 12 V and a no-load speed of 3800 rpm with peak torque 300 mNm. The optical shaft encoder that is mounted on each motors shaft gives the feedback control to the main processing unit i.e. a RISC based microcontroller, the Atmel AtMega16. A Pentium based processor is used for image processing.A video camera is used to acquire video and the code has been developed on assumption of uniform background using adaptive histogram based edge detection method. A video camera acquire real time video stream and an algorithm searches the video for predefined objects to calculate their location relative to reference axes. Once the position coordinates with respect to reference have been calculated, angles for each respective disk are determined using the algorithm based on the inverse kinematics. DH-parameters based modeling of the robot is used to apply inverse kinematics .

 Study of position control is main concern of the work, so derivation of Jacobian, for velocity control is beyond the scope of this work The decision and priority to pot the disk is based on its proximity to the striker or to the hole, and then near to home position of the robot manipulator. The scaled down robot is developed as a prototype to implement and prove image processing based control concepts. To achieve precise, accurate and stable system, PID control has been implemented on each motor. 
The manipulator is limited to two linked manipulator with one prismatic and one revolute joint. The material used is Mild steel and Aluminum. Dimensions of the base hardware are (0.61 x 0.18 x 0.12). Fig. 2 shows the fabricated manipulator base and striking unit. Fig. 3 shows the same manipulator designed in the Pro/Engineer environment. 
 
 
Fig. 2 Robot fabricated manipulator 
 
The mechanical structure is divided into two parts, base hardware and the striking unit. The base hardware holds the striking unit. A motor with incremental encoder mounted on the base unit is connected to the striking mechanism through chain transmission. The use of spur gear with the gearing ratio of 20 teeth to 48 teeth reduces the speed of the motor from 3800 rpm to 1583 rpm at no load. The striking unit consists of the rotational motor, assembly that contains striking plunger and locking motor. A motor to produce the rotation of the striking mechanism is directly coupled with the mechanism because in this way it offers more control and ease to stop the motor at a particular desired angle. 
 
 
Fig. 3 Pro- Engineering Model of robot manipulator 
 
The rotational motor is restricted to 180 degree with a bumper system. An encoder is also mounted on the rotational motor to acquire position feedback. The locking motor gives both the pushing and pulling force if supplied the alternative voltages. The locking of the striker is done with the help of hooking mechanism that operates when locking motor is given 12 V and on unlocking the clinched parts of hooking mechanism set the striking mechanism plunger free to move in the translational direction due to the preloaded spring force stored in it. This force is transferred to the striker that further strikes the target to pot it in the carom hole. The use of four rods and the railing path for the rotational assembly ensures its smooth motion. The use of ball bearing future lessens the load on the motors. 
                         