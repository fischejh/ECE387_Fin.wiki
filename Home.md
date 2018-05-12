Welcome to the ECE387_Mid wiki!

# What is the GY-521 MPU 6050?
GY-521 is the model number of the manufactured circuit. <br>
MPU 6050 is the model of chip that provides the main function on the circuit. <br>
This chip includes a 3 axis accelerometer, providing 6 ... and a gyroscope, providing 6 DOF(degrees of freedom) <br>
There is also a 16 ADC(Analog Digital Converter) allowing the chip to read all both values for x, y, and z simultaneously. <br>
The circuit is setup to use I2C as slave, although it has extra auxiliary pins that allow it to act as master to another GY-521 board. <br>

## GY-521 Pin Out:
**VCC** -> Uses 3.3V power <br>
**GND** -> Set to Ground <br>
**SCL**  -> I2C Clock Line <br>
**SDA** -> I2C Data line <br>
**XDA** -> Auxiliary I2C Data Line <br>
**XCL** -> Auxiliary I2C Clock Line <br>
**AD0** -> Alternative Address (This can be set to Ground or 3.3V to change the address for using multiple chips) <br>
**INT** -> Interrupt <br>

# Coding for the GY-521
The setup I used while programming the GY-521 included an Arduino Mega 2560, 4 LEDs and an LCD screen (both for testing) and an L293D for motor control. <br>
I used the Wire.h library for I2C communication.(https://github.com/PaulStoffregen/Wire)<br>
The LiquidCrystal.h library was also used to print out to LCD for testing.(https://github.com/arduino-libraries/LiquidCrystal/blob/master/src/LiquidCrystal.h)<br>

# What is the Nrf24l01?
The Nrf24l01 is a low power radio frequency chip used for wireless communication<br>
This chip has 2Mbps RF transceiver IC at 2.4GHz.<br>
The chip has a 1000 meter range LOS.

## Nrf24l01 Pin Out:
**V+** --> Uses 3.3V power <br>
**GND** --> Set to Ground <br>
**CSN** --> SPI Chip Select <br>
**CE** --> Chip Enable Activates RX or TX mode <br>
**MOSI** --> SPI Slave Data Input <br>
**SCK** --> SPI Clock <br>
**IRQ** --> Maskable interrupt pin <br>
**MISO** --> SPI Slave Data Output, with tri-state option

# Coding for the nRF24l01
I programmed this with the same setup including the L293D for motor control.<br>
I used the SPI, nRF24L01, and RF24 libraries to set up a pipe frequency and message to send on one arduino, then have another arduino receive the the data and preform a check as a way to control the motors remotely.


## Pin Setup:
### Arduino 1
<b>nRF240L01 Transmitter</b><br>
* V+ -> 3.3v<br>
* GND -> GND<br>
* CE -> 9<br>
* CSN -> 10<br>
* MOSI -> 11<br>
* MISO -> 12<br>
* SCK -> 13<br>

<b>GY-521</b><br>
* VCC -> 3.3v<br>
* GND -> GND<br>
* SCL -> 21<br>
* SDA -> 20<br>

### Arduino 2
<b>nRF240L01 Receiver</b><br>
* V+ -> 3.3v<br>
* GND -> GND<br>
* CE -> 9<br>
* CSN -> 10<br>
* MOSI -> 11<br>
* MISO -> 12<br>
* SCK -> 13<br>
<b>LED</b><br>
* Green Right -> 2<br>
* Green Left -> 3<br>
* Red Right -> 4<br>
* Red Left -> 5<br>
<b>L293D</b><br>
* 1(Enable1,2) -> 36<br>
* 2(Input 1) -> 38<br>
* 3(Output 1) -> Left Motor 1<br>
* 6(Output 2) -> Left Motor 2<br>
* 7(Input 2) -> 40<br>
* 8(VCC 2) -> 9v (external)<br>
* 9(Enable3,4) -> 34<br>
* 10(Input 3) -> 32<br>
* 11(Output 3) -> Right Motor 2<br>
* 14(Output 4) -> Right Motor 1<br>
* 15(Input 4) -> 30<br>
* 16(VCC 1) -> 5V<br>

# Added Value:
 Wrote personalized pipeline to set up a unique control scheme<br>
 Implemented tweaks in code to display data in a more readable way and reduce noise.<br>
 programmed LCD to print out data clearly.<br>
 Coded four LEDs to light depending on position of the GY-521 for testing.<br>
 Coded L293D to control two motors in a "Car" setting allowing for forwards, backwards and rotational movement.

## Reference:
https://github.com/maniacbug/RF24
https://playground.arduino.cc/Main/MPU-6050
https://www.arduino.cc/en/Tutorial/LiquidCrystalDisplay
http://www.ti.com/product/L293D