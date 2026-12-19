# Arduino Differential Drive Robot Boilerplate
Design and build an autonomous OOP-controlled differential drive mechatronic prototype for transportation within an industrial storage warehouse. Your system's core functions are to follow a black line and avoid objects. It should also provide a basic UI that informs observers of its current state. The test track will be provided to you.

## Core Components
1. 2x [Continuous Servo Motors](https://github.com/TempeHS/TempeHS_Ardunio_Boilerplate/tree/main/TempeHS_Sensor_Catalogue/Examples/ContinuosServo)
2. 2x Servo Wheels
3. 1x Omni-Wheel
4. Arduino Uno
6. HC-SR04 Ultrasonic Sensor
7. 5 Channel Digital Line Finder or 1 or more Digital/Analog Line Finder
8. Chasis
9. Dupont Cables
10. 2x 3.7v 18650 Polymer Lithium Ion Battery
11. 2x LiPo holder
12. XL4015 DC to DC Converter Module (alternative to use Diodes in series)
13. 5x20 PCB Fuse holder 
14. 5x20 fuse
15. 2x 100µF 25v capacitors

See also [Premium Components](https://github.com/TempeHS/TempeHS_Ardunio_Boilerplate/blob/main/Arduino_Differential_Drive_Robot/Premium_Components.md) for higher-grade wheels and servos.

## Optional Components
1. Micro Servo Motor - mount ultrasonic sensor
2. Micro Switch - collision detection
3. [IIC LCD Screen](https://github.com/TempeHS/TempeHS_Ardunio_Boilerplate/tree/main/TempeHS_Sensor_Catalogue/Examples/IIC_1602_LCD)
4. [IIC TZT TCS34725](https://github.com/TempeHS/TempeHS_Ardunio_Boilerplate/tree/main/TempeHS_Sensor_Catalogue/Examples/IIC_TCS34725_RGB_Color_Sensor) RGB color sensor
5. DHT22 Temperature & Humidity sensor ([improve ranger accuracy](https://github.com/SpulberGeorge/EasyUltrasonic/tree/main))
