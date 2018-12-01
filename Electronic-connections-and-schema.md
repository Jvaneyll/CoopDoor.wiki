# Electronic connections and schema

![Connection scheme of hardwares](https://github.com/Jvaneyll/CoopDoor/blob/master/schemas/Circuit%20schema.png)

The circuit is made of 5 main parts:
1. The power supply circuit (bottom) : the solar panel is connected to the power input in PWM voltage regulator. The latter connects to the battery for night energy storage and output current directly to the L298 H bridge and to the 5V step-down regulator. On the latter both input are connected to continuous 12V as the circuit will continuously be under tension (possibility to use one as a "on-off" switch);
2. The electronic circuit powering : from the step-down, 5V current is input into the "Bat" pin of Trinket M0 (yellow) while the ground (black) is connected to the ground of L298H bridge, large enough to welcome all grounds of the circuit. From the 3V output of Trinket MO, power is supplied to the RTC clock (red) and its ground to the L298 ground (black);
![Pin connections on Trinket M0](https://github.com/Jvaneyll/CoopDoor/blob/master/pictures/IMG_0871.jpg)
3. The electronic connection for RTC clock reading : These connections will allow to read the current time in controller. As the clock is an I2C protocol, the Trinket port 2 is connected to SCL pin of the clock (dark blue) and the Trinket port 0 to the SDA pin of the clock (light yellow).
![Pin connections on RTC clock](https://github.com/Jvaneyll/CoopDoor/blob/master/pictures/IMG_0868.jpg)
WARNING !!! As the device I bought is made to go on a RPi, it does not have in-built pull-up resistors that prevent the floating values to be received by the Trinket. Therefore, one needs to manually makes these pull-up connections on both pins on this device as illustrated by the purple circuit. A 10k Ohms resistance has been used.
![Pull-up resistors sealed in thermo on RTC clock](https://github.com/Jvaneyll/CoopDoor/blob/master/pictures/IMG_1239.jpg)
4. The electronic connection for L298 H-bridge control : These will allow to control the motor direction and speed from the Trinket. Trinket M0 pins 1, 3 and 4 are respectively connected to pins IN1, ENA and IN2 of L298 bridge (green, orange and light grey);
![Pin connections on H-bridge](https://github.com/Jvaneyll/CoopDoor/blob/master/pictures/IMG_1236.jpg)
5. The DC motor power supply from H-bridge : The polarities of the DC motor are connected to the 12V "MOTORA" outputs of the H bridge. Polarity does not matter as we will be able to programmatically control the directions. 
