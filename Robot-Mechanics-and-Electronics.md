# Calculation of the driving system

![Screenshot 2023-10-13 104551](https://github.com/dianaiaurum/ROS2-Raspberry-PI-Intelligent-Vision-Robot/assets/110173639/1c252480-db9b-4759-b9b0-e16911962704)

The control unit, motor driver and motor make the driving system, while the battery and voltage converter make up the power system. The driving and power systems, alongside the wheels, make up the mechanics of the robot. In order to design the mechanics system, first the driving system has to be designed, then the power system. The design of the driving system is reliant on the motor. The power system is dependent on the power source. Therefore, the process of choosing the motors and the battery is detailed below. 


## Motors

### Torque

Maximum torque determines a motor's capacity to accelerate mass and facilitate robot movement. The required total torque for the robot can be calculated with the following formula, where Frobot is the force needed to move the robot and 𝑟𝑤ℎ𝑒𝑒𝑙 is the wheel radius:
* 𝜏𝑟𝑜𝑏𝑜𝑡 = 𝐹𝑟𝑜𝑏𝑜𝑡 ∗ 𝑟𝑤ℎ𝑒𝑒𝑙 

Because the robot has more than one motor and they never run at 100 capacity, the force for each motor is calculated with the following formula*:
* 𝐹𝑟𝑜𝑏𝑜𝑡 = 𝐹𝑡𝑜𝑡𝑎𝑙/𝑁∗𝜂

Where N is the number of motors and 𝜂 is the efficiency of the motor. The total force Ftotal is the maximum force the robot might need to accelerate from rest to going up a slope. The total force is a sum of the of the acceleration force Fa, the downhill-slope force FH and the friction force FR.
*𝐹𝑡𝑜𝑡𝑎𝑙 = 𝐹𝑎 + 𝐹𝐻 + 𝐹𝑅 

These forces can be calculated with the following formulas:
* 𝐹𝑎 = 𝑚 ∗ 𝑎 
* 𝐹𝐻 = 𝐹𝐺 ∗ 𝑠𝑖𝑛 𝛼 
* 𝐹𝑅 = 𝜇 ∗ 𝐹𝐺 ∗ 𝑐𝑜𝑠 𝛼
* 𝐹𝐺 = 𝑚 ∗ 𝑔 

Where m is the robot mass, 𝛼 is the slope angle, 𝜇 is the friction coefficient, g is the gravitational acceleration, and a is the robot acceleration. The friction coefficient and the gravitational acceleration are constants:
* 𝑔 = 10 𝑚/𝑠^2
* 𝜇 = 0.19
The friction coefficient 𝜇 is the friction coefficient of TPU, the material from which the 
robot tracks are made.

The mass, acceleration and slope angle are chosen as requirements from our system:
* 𝑚 = 1.5 𝑘𝑔
* 𝑎 = 0.25 𝑚/s^2
* 𝛼 = 5°

Based on the requirements, we have:
* 𝐹𝑎 = 0.4 𝑁 
* 𝐹𝐻 = 1.2 𝑁
* 𝐹𝑅 = 2.8 𝑁
* 𝐹𝐺 = 15 𝑁 
* 𝐹𝑡𝑜𝑡𝑎𝑙 = 19.4 𝑁 

For the pet sitter robot:
* 𝑁 = 2 * 𝑟 = 0.026𝑚 

We want a motor with at least:
* 𝜂 = 0.6

Then:
* 𝐹𝑟𝑜𝑏𝑜𝑡 = 16 𝑁

The minimum torque of the motor:
* 𝜏𝑟𝑜𝑏𝑜𝑡 = 0.42 𝑁𝑚


### Angular Velocity

Another common specification that motors are classified by is the angular velocity and is most common expressed in rpm (revolutions per minute). However, to calculate it, we need to express it first in rad/s:
* 𝜔𝑟𝑜𝑏𝑜𝑡 = 𝑣𝑟𝑜𝑏𝑜𝑡/𝑟𝑤ℎ𝑒𝑒𝑙

Where 𝑣𝑟𝑜𝑏𝑜𝑡 is the velocity of the robot and 𝑟𝑤ℎ𝑒𝑒𝑙 is the radius of the wheel. A minimum velocity for the robot is chosen:
* 𝑣𝑟𝑜𝑏𝑜𝑡 = 0.3 𝑚/𝑠

Therefore, the angular velocity of the motor needs to be at least:
* 𝜔𝑟𝑜𝑏𝑜𝑡 = 11.5 𝑟𝑎𝑑/s
* 𝜔𝑟𝑜𝑏𝑜𝑡 = 110 𝑟𝑝𝑚

Taking into account the computed values, the DC motor CHR-GM25-370 was chosen, with the following specifications:
* 𝜏𝑚𝑜𝑡𝑜𝑟 = 0.5 𝑁𝑚 
* 𝜔𝑚𝑜𝑡𝑜𝑟 = 130 𝑟𝑝𝑚


### Power source:
The main power consumers of the system are the controller, the camera and the motors. The controller consumes 2.5 Amperes (A), the motors consume 0.2 Amperes each and the camera another 0.2 Amperes. Therefore, we can calculate a consumption current 𝐼𝑚𝑎𝑥 for when the robot is moving and the camera is active, a consumption current 𝐼𝑚𝑒𝑑 for when the camera is active but the robot is stationary, and a consumption current 𝐼𝑚𝑖𝑛 for when the user is not connected to the robot.
* 𝐼𝑚𝑎𝑥 = 3.1 𝐴
* 𝐼𝑚𝑒𝑑 = 2.7 𝐴
* 𝐼𝑚𝑎𝑥 = 2.5 𝐴