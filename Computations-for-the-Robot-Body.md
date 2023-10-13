# Robot body

## Calculation of the main mechanical components

The main component of the robot is the robot base. The robot base encases the front motor support and the back wheels’ axis support. Therefore, the dimensions of the motor (the motor diameter Dmotor, the motor length Lmotor, the axis length Laxis and the axis diameter Daxis) will be referenced in the following calculations:
 * 𝐷𝑚𝑜𝑡𝑜𝑟 = 25 𝑚𝑚 (3.1)
 * 𝐿𝑚𝑜𝑡𝑜𝑟 = 52 𝑚𝑚 (3.2)
 * 𝐷𝑎𝑥𝑖𝑠 = 4 𝑚𝑚 (3.3)
 * 𝐿𝑎𝑥𝑖𝑠 = 8 𝑚𝑚 (3.4)
The motor can be attached with two M3 screws.


### Motor support

The motor casing is designed to encase the motor and hold it in place through the fitting. The clearance csupport takes into consideration both the fitting of the motor as well as the imperfections resulting from 3D printing. Therefore, the inner diameter dsupport of the motor casing is:
* 𝑐𝑠𝑢𝑝𝑝𝑜𝑟𝑡 = 3.92 𝑚𝑚 (3.5)
* 𝑑𝑠𝑢𝑝𝑝𝑜𝑟𝑡 = 𝑑𝑚𝑜𝑡𝑜𝑟 + 𝑐𝑠𝑢𝑝𝑝𝑜𝑟𝑡 (3.6)
* 𝑑𝑠𝑢𝑝𝑝𝑜𝑟𝑡 = 25 + 3.92 (3.7)
* 𝑑𝑠𝑢𝑝𝑝𝑜𝑟𝑡 = 28.92 𝑚𝑚 (3.8)
The thickness of the support is 2mm. Therefore, the outer diameter Dsupport is:
* 𝐷𝑠𝑢𝑝𝑝𝑜𝑟𝑡 = 𝑑𝑠𝑢𝑝𝑝𝑜𝑟𝑡 + 2 (3.9)
* 𝐷𝑠𝑢𝑝𝑝𝑜𝑟𝑡 = 34.92 𝑚𝑚 (3.10)

The length of the support Lsupport is computed to fit both motors and position them outside the base’s body. The more distance between the wheels, the less likely it is for the motor to topple over. This clearance also takes into consideration the wiring of the motors. The extra length lsupport is:
𝑙𝑠𝑢𝑝𝑝𝑜𝑟𝑡 = 76 𝑚𝑚 (3.11)

The total length of the support:
* 𝐿𝑠𝑢𝑝𝑝𝑜𝑟𝑡 = 𝐿𝑚𝑜𝑡𝑜𝑟 ∗ 2 + 𝑙𝑠𝑢𝑝𝑝𝑜𝑟𝑡 (3.12)
* 𝐿𝑠𝑢𝑝𝑝𝑜𝑟𝑡 = 52 𝑚𝑚 ∗ 2 + 76 (3.11)
* 𝐿𝑠𝑢𝑝𝑝𝑜𝑟𝑡 = 180 𝑚𝑚 (3.12)


### Wheels

The shaft of the wheel attaches to the motor, so its diameter Dshaft_front is the same as the diameter of the motor.
* 𝐷𝑠ℎ𝑎𝑓𝑡_𝑓𝑟𝑜𝑛𝑡 = 𝐷𝑚𝑜𝑡𝑜𝑟 (3.13)
* 𝐷𝑠ℎ𝑎𝑓𝑡_𝑓𝑟𝑜𝑛𝑡 = 25 𝑚𝑚 (3.14)

The total diameter of the front wheel Dwheel is calculated so that the robot will be, at its lowest point, 13.5mm off the ground:
* 𝐷𝑤ℎ𝑒𝑒𝑙 = 𝐷𝑠ℎ𝑎𝑓𝑡_𝑓𝑟𝑜𝑛𝑡 + 13.5 ∗ 2 (3.15)
* 𝐷𝑤ℎ𝑒𝑒𝑙 = 52 𝑚𝑚 (3.16)

The fixing holes for M3 screws go through the wheel and are positioned to align with the motor.


### Back wheels shaft

Since the traction of the robot is in the front, the back wheels are just for support. They are attached to a shaft that goes from one end of the robot base to the other and is passed through a 688ZZ ball bearing fixed in the robot cover. The dimensions of the bearing, where Dbearing is the outer diameter, dbearing is the inner diameter and tbearing is the thickness:
* 𝐷𝑏𝑒𝑎𝑟𝑖𝑛𝑔 = 16 𝑚𝑚 (3.17)
* 𝑑𝑏𝑒𝑎𝑟𝑖𝑛𝑔 = 8 𝑚𝑚 (3.18)
* 𝑡𝑚𝑜𝑡𝑜𝑟 = 25 𝑚𝑚 (3.19)

![Screenshot 2023-10-13 104107](https://github.com/dianaiaurum/ROS2-Raspberry-PI-Intelligent-Vision-Robot/assets/110173639/8bfec8f3-9f1e-439d-8d61-daec061a2e5d)

The diameter of the shaft Dshaft_back is chosen so that it can fit in the ball bearing:
* 𝐷𝑠ℎ𝑎𝑓_𝑏𝑎𝑐𝑘 = 𝐷𝑏𝑒𝑎𝑟𝑖𝑛𝑔 − 0.1 (3.20)
* 𝐷𝑠ℎ𝑎𝑓_𝑏𝑎𝑐𝑘 = 7.9 𝑚𝑚 (3.21)

The length of the shaft Lshaft_back is equal to the length of the motor support in the front so that the two sets of wheels will be aligned:
* 𝐿𝑠ℎ𝑎𝑓_𝑏𝑎𝑐𝑘 = 𝐿𝑠𝑢𝑝𝑝𝑜𝑟𝑡 (3.22)
* 𝐷𝑠ℎ𝑎𝑓_𝑏𝑎𝑐𝑘 = 180 𝑚𝑚 (3.23)

![Screenshot 2023-10-13 104152](https://github.com/dianaiaurum/ROS2-Raspberry-PI-Intelligent-Vision-Robot/assets/110173639/aae4a5fa-196e-453f-89b7-c58e1f191fed)

