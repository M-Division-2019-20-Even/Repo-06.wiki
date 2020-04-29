###  Carrom robot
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
for technological evolution .![](https://www.researchgate.net/profile/Muhammad_Zubair9/publication/235981068/figure/fig3/AS:667806735560704@1536228941103/Complete-flow-diagram-of-the-system.jpg)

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

![](https://www.researchgate.net/profile/Muhammad_Zubair9/publication/235981068/figure/fig4/AS:667806735544321@1536228941118/Robot-fabricated-manipulator.jpg)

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
The concept of developing a gaming board is to build some intelligent system capable of playing carom board game. Robot manipulator made for this purpose is a two (d.o.f) degree of freedom PR robot. Two servo motors are used in the design, one motor to produce the translational motion along the x-axis while the other produces rotational motion about z-axis. These motors are DC coreless, rated at 12 V and a no-load speed of 3800 rpm with peak torque 300 mNm. The optical shaft encoder that is mounted on each motors shaft gives the feedback control to the main processing unit i.e. a RISC based microcontroller, the Atmel AtMega16. A Pentium based processor is used for image processing.A video camera is used to acquire video and the code has been developed on assumption of uniform background using adaptive histogram based edge detection method. A video camera acquire real time video stream and an algorithm searches the video for predefined objects to calculate their location relative to reference axes. Once the position coordinates with respect to reference have been calculated, angles for each respective disk are determined using the algorithm based on the inverse kinematics. DH-parameters based modeling of the robot is used to apply inverse kinematics .![Model of robot manipulator](https://www.researchgate.net/profile/Muhammad_Zubair9/publication/235981068/figure/fig5/AS:667806735548418@1536228941277/Pro-Engineering-Model-of-robot-manipulator.jpg)

 Study of position control is main concern of the work, so derivation of Jacobian, for velocity control is beyond the scope of this work The decision and priority to pot the disk is based on its proximity to the striker or to the hole, and then near to home position of the robot manipulator. The scaled down robot is developed as a prototype to implement and prove image processing based control concepts. To achieve precise, accurate and stable system, PID control has been implemented on each motor. 
The manipulator is limited to two linked manipulator with one prismatic and one revolute joint. The material used is Mild steel and Aluminum. Dimensions of the base hardware are (0.61 x 0.18 x 0.12).  
 
The mechanical structure is divided into two parts, base hardware and the striking unit. The base hardware holds the striking unit. A motor with incremental encoder mounted on the base unit is connected to the striking mechanism through chain transmission. The use of spur gear with the gearing ratio of 20 teeth to 48 teeth reduces the speed of the motor from 3800 rpm to 1583 rpm at no load. The striking unit consists of the rotational motor, assembly that contains striking plunger and locking motor. A motor to produce the rotation of the striking mechanism is directly coupled with the mechanism because in this way it offers more control and ease to stop the motor at a particular desired angle.

![](https://www.researchgate.net/profile/Muhammad_Zubair9/publication/235981068/figure/fig6/AS:667806735532034@1536228941300/PR-Manipulator-with-all-the-frames-to-calculate-DH-parameters-Between-the-initial-and.jpg) 
 
 
 
The rotational motor is restricted to 180 degree with a bumper system. An encoder is also mounted on the rotational motor to acquire position feedback. The locking motor gives both the pushing and pulling force if supplied the alternative voltages. The locking of the striker is done with the help of hooking mechanism that operates when locking motor is given 12 V and on unlocking the clinched parts of hooking mechanism set the striking mechanism plunger free to move in the translational direction due to the preloaded spring force stored in it. This force is transferred to the striker that further strikes the target to pot it in the carom hole. The use of four rods and the railing path for the rotational assembly ensures its smooth motion. The use of ball bearing future lessens the load on the motors. 

![](https://www.researchgate.net/profile/Muhammad_Zubair9/publication/235981068/figure/tbl1/AS:667806735532047@1536228941798/46.png)

## Some of the carrom board robots

1. In one of the institutes, they made this carrom playing bot in a TECHNICAL SUMMER PROJECT 16.It takes snapshots before every move through a webcam and detects the coin as black and white using image processing. Using an algorithm it decides all possible shots and selects the best one. 
![](https://github.com/M-Division-2019-20-Even/Repo-06/blob/master/IMG_20200429_130123.jpg)

2. Carrom playing Robotic arm

![](https://github.com/M-Division-2019-20-Even/Repo-06/blob/master/maxresdefault.jpg)


3. A vision guided intelligent cartesian robot playing a game of carrom. The robot can be programmed for a wide variety of intelligent tasks like chess playing robot, billiards playing robot, assembling robot,bin sorting,palletising etc.
![](https://github.com/M-Division-2019-20-Even/Repo-06/blob/master/IMG_20200429_125853.jpg)


4. Carrom playing robot exhibited during Singapore Robotic games 2005

 ![](https://github.com/M-Division-2019-20-Even/Repo-06/blob/master/images.jpeg)

## YouTube links to the above mentioned robots.
1.https://youtu.be/zO7UWYddKAI
2.https://youtu.be/0rSNukPwh3o
3.https://youtu.be/rLeYTaSe_hE
4.https://youtu.be/jHkRSSSksBA




## REFERENCES
[1]  J. J. Craig, Introduction to Robotics, Mechanics and Control, 2nd Edition published by Wesley, ISBN-13: 9780201095289, 1999.
[2]  C. Crane, J. Duffy Kinematic Analysis of Robot Manipulators, 1st Edition published by Cambridge University Press, ISBN-13: 9780521047937, 1998.
[3]  R. Lafore, Turbo C Programming for the PC, Revised edition published by prentice hall, ISBN-13:9780672226601, 1988. [4]  H. Roh, J. Kim, “Manipulator modelling from DH Parameters,” In proc. of 30th Annual Conference of the IEEE Industrial Electronics Society, Busan Korea 2004.
[5]  M. U. khan, N. Iqbal, “Control of robot arm PA-10 using camera vision,” In Proc. of International Bhurban Conference on Applied Sciences & Technology, pages 97-103, Bhurban Pakistan 2007.
[6]  E. M. Schwartz, R. Manseur, “Non-commensurate manipulator jocabian,” In Proc. of the IASTED International Conference, Salzburg, Austria 2003.
[7]K. Altaf, A. Akhtar, S. Rahman and J. Iqbal, “Design, implementation and real-time digital control of a cart-mounted inverted pendulum using Atmel AVR Microcontroller,” In Proc. of the 6th WSEAS International Conf. on Signal Processing, Robotics and Automation, Greece 2007.
[8]S. Kucuk and Z. Bingul, “The Inverse Kinematics Solutions of Industrial Robot Manipulators,” In Proc. Of the IEEE International Conference on Mechatronics, pages 274-279, Turkey 2004. 
[9]  K. Kim, “Algorithms and evaluation for object detection and tracking in computer visiong,” Phd thesis, University of Mariland, USA, 2005. 
[10]  S. Ekvall, D. Kragic, “Receptive Field Co-occurrence Histograms for Object Detection,” In proc. IEEE/RSJ International Conference on Intelligent Robots and Systems, pages 84-89, 2005. 
[11]   “AT Mega16 data sheet,” AVR microcontroller 2009, California, USA. 
[12]  ABU Robocon 2009, [Online]. Available: http://www.aburobocon 2009.com [13]  RoboCup 2009, [Online]. Available: http://www.robocup2009.org 


### Components
we have observed that the following components are used in the above carrom robot .
these components works in the following manner
|sl no | components used | working |
|-|-|-|
|1|dc motor |it enables the movement of subsystems |
|2|camera |it is used to identify the position of coins |
|3|IR sensor |it is used to detect the position of hole in carrom board and to detect the coins|
|4|arduino mega 2560|it is used to control the system through programming|
|5|stepper motor|it enables the movement of subsystem according to angle |
|6|acrylic and metal sheets|it forms the body of system|
|7|nuts and bolts|these are used in construction of robot that is to connect parts|
|8|clamps|it is used to hold the rods in carrom robot|
|9|relay circuit|it helps in guiding the motors|
|10|LEDs|it is used to indicate whether the robot is in ON or OFF|
|11|steel rods|it enables the movement of system|

                         