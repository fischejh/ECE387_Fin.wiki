#include <LiquidCrystal.h><br>
#include <Wire.h>

const int MPU_addr = 0x68;<br>
int16_t AcX,AcY,AcZ,Tmp,GyX,GyY,GyZ;<br>
<b>float averageGyroX;<br>
float averageGyroY;<br>
float averageGyroZ;

<b>float averageAccX;<br>
float averageAccY;<br>
float averageAccZ;

float pitchGyro;<br>
float rollGyro;<br>
float yawGyro;

float innerClock;<br>
float timeInterval = 0;<br>
int loop_counter = 1;<br>
float averageInterval;<br>
int lcd_loop_counter;<br>
int angle_pitch_buffer;<br>
int angle_roll_buffer;<br>
int angle_yaw_buffer;

LiquidCrystal lcd(7,8,9,10,11,12); //lcd display<br>
//end config

void setup() {
  
  <b>Serial.begin(115200);<br>
  lcdSetup();<br>
  imuSetup();<br>
  innerClock = micros();
  
  <b>//LED Control<br>
  pinMode(2,OUTPUT);<br>
  pinMode(3,OUTPUT);<br>
  pinMode(4,OUTPUT);<br>
  pinMode(5,OUTPUT);<br>
  //Motor Control<br>
  pinMode(36, OUTPUT);<br>
  pinMode(34, OUTPUT);<br>
  pinMode(40 ,OUTPUT);<br>
  pinMode(38 ,OUTPUT);<br>
  pinMode(32 ,OUTPUT);<br>
  pinMode(30 ,OUTPUT);
}

void loop() {

<b>innerClock = micros();
 
//imu

Wire.beginTransmission(MPU_addr);<br>
Wire.write(0x3B);<br>
Wire.endTransmission(false);<br>
Wire.requestFrom(MPU_addr,14,true);<br>
AcX = Wire.read() << 8| Wire.read();<br>
AcY = Wire.read() << 8| Wire.read();<br>
AcZ = Wire.read() << 8| Wire.read();<br>
Tmp = Wire.read() << 8| Wire.read();<br>
GyX = Wire.read() << 8| Wire.read();<br>
GyY = Wire.read() << 8| Wire.read();<br>
GyZ = Wire.read() << 8| Wire.read();

<b>// starting level gyro calibration<br>
GyX = GyX - averageGyroX; <br>
GyY = GyY - averageGyroY;<br>
GyZ = GyZ - averageGyroZ;

// convert raw value to pitch,roll, yaw angle <br>
    // 65.5 is 1dps, 250hz is the refresh rate<br>
pitchGyro += GyX*0.000061;<br>
rollGyro += GyY*0.000061;<br>
yawGyro += GyZ*0.000061;

<b>//LED Control
if ((angle_pitch_buffer < -60)||(angle_roll_buffer > 60)){<br>
  digitalWrite(2,HIGH);<br>
} else {<br>
  digitalWrite(2,LOW);<br>
}<br>
if ((angle_pitch_buffer < -60)||(angle_roll_buffer < -60)){<br>
  digitalWrite(3,HIGH);<br>
} else {<br>
  digitalWrite(3,LOW);<br>
}<br>
if ((angle_pitch_buffer > 60)||(angle_roll_buffer > 60)){<br>
  digitalWrite(4,HIGH);<br>
} else {<br>
  digitalWrite(4,LOW);<br>
}<br>
if ((angle_pitch_buffer > 60)||(angle_roll_buffer < -60)){<br>
  digitalWrite(5,HIGH);<br>
} else{<br>
  digitalWrite(5,LOW);<br>
}

<b>//Motor controller<br>
if (angle_pitch_buffer > 60){<br>
  analogWrite(34, 255);<br>
  digitalWrite(32,HIGH);<br>
  digitalWrite(30,LOW);<br>
  analogWrite(36, 255);<br>
  digitalWrite(40,HIGH);<br>
  digitalWrite(38,LOW);<br>
} else if (angle_pitch_buffer < -60){<br>
  analogWrite(34, 255);<br>
  digitalWrite(32,LOW);<br>
  digitalWrite(30,HIGH);<br>
  analogWrite(36, 255);<br>
  digitalWrite(40,LOW);<br>
  digitalWrite(38,HIGH);<br>
} else if (angle_roll_buffer > 60){<br>
   analogWrite(34, 255);<br>
  digitalWrite(32,HIGH);<br>
  digitalWrite(30,LOW);<br>
  analogWrite(36, 255);<br>
  digitalWrite(40,LOW);<br>
  digitalWrite(38,HIGH);<br>
} else if (angle_roll_buffer < -60){<br>
   analogWrite(34, 255);<br>
  digitalWrite(32,LOW);<br>
  digitalWrite(30,HIGH);<br>
  analogWrite(36, 255);<br>
  digitalWrite(40,HIGH);<br>
  digitalWrite(38,LOW);<br>
} else {<br>
  digitalWrite(34,LOW);<br>
  digitalWrite(36,LOW);<br>
}<br>

//lcd display
 
writeLCD();

Serial.println(micros() - innerClock);<br>
while(micros() - innerClock < 4000);<br>
}

void writeLCD(){<br>
  if(lcd_loop_counter == 14)lcd_loop_counter = 0;                      //Reset the counter after 14 characters<br>
  lcd_loop_counter ++;            //Increase the counter<br>
  if(lcd_loop_counter == 1){<br>
    angle_pitch_buffer = (int)pitchGyro*10;<br>
    lcd.setCursor(6,0);<br>
    }<br>
  if(lcd_loop_counter == 2){<br>
    if(angle_pitch_buffer < 0)lcd.print("-");                          //Print - if value is negative<br>
    else lcd.print("+");                                                 //Print + if value is negative<br>
  }<br>
  if(lcd_loop_counter == 3)lcd.print((abs(angle_pitch_buffer)/1000));   <br>
  if(lcd_loop_counter == 4)lcd.print((abs(angle_pitch_buffer)/100)%10);//Print second number<br>
  if(lcd_loop_counter == 5)lcd.print((abs(angle_pitch_buffer)/10)%10); //Print third number<br>
  if(lcd_loop_counter == 6)lcd.print(".");                             //Print decimal point<br>
  if(lcd_loop_counter == 7)lcd.print(abs(angle_pitch_buffer)%10);      //Print decimal number

  if(lcd_loop_counter == 8){<br>
    angle_roll_buffer = (int)rollGyro * 10;<br>
    lcd.setCursor(6,1);<br>
  }<br>
  if(lcd_loop_counter == 9){<br>
    if(angle_roll_buffer < 0)lcd.print("-");                           //Print - if value is negative<br>
    else lcd.print("+");                                               //Print + if value is negative<br>
  }<br>
  if(lcd_loop_counter == 10)lcd.print(abs(angle_roll_buffer)/1000);    //Print first number<br>
  if(lcd_loop_counter == 11)lcd.print((abs(angle_roll_buffer)/100)%10);//Print second number<br>
  if(lcd_loop_counter == 12)lcd.print((abs(angle_roll_buffer)/10)%10); //Print third number<br>
  if(lcd_loop_counter == 13)lcd.print(".");                            //Print decimal point<br>
  if(lcd_loop_counter == 14)lcd.print(abs(angle_roll_buffer)%10);      //Print decimal number}


}<br>
void imuSetup(){<br>
  Wire.begin();<br>
  Wire.beginTransmission(MPU_addr);<br>
  Wire.write(0x6B);<br>
  Wire.write(0);<br>
  Wire.endTransmission(true);

 
  // set the acc to +/- 8g

  Wire.beginTransmission(MPU_addr);<br>
  Wire.write(0x1C);<br>
  Wire.write(0x10);<br>
  Wire.endTransmission();

  // set the gyro to 500dps

  Wire.beginTransmission(MPU_addr);<br>
  Wire.write(0x1B);<br>
  Wire.write(0x08);

  Wire.endTransmission();<br> 
  calibration();
  }

void calibration()
{
  lcd.setCursor(0,0);<br>
  lcd.print("Calibrating...");
  
  float gyroXSum = 0;<br>
  float gyroYSum = 0;<br>
  float gyroZSum = 0;<br>
  float accXSum = 0;<br>
  float accYSum = 0;<br>
  float accZSum = 0;

  for(int i = 0; i < 2000; i++)
  {
    
    Wire.beginTransmission(MPU_addr);<br>
    Wire.write(0x3B);<br>
    Wire.endTransmission(false);<br>
    Wire.requestFrom(MPU_addr,14,true);

    AcX = Wire.read() << 8| Wire.read();<br>
    AcY = Wire.read() << 8| Wire.read();<br>
    AcZ = Wire.read() << 8| Wire.read();<br>
    Tmp = Wire.read() << 8| Wire.read();<br>
    GyX = Wire.read() << 8| Wire.read();<br>
    GyY = Wire.read() << 8| Wire.read();<br>
    GyZ = Wire.read() << 8| Wire.read();

    gyroXSum = gyroXSum + GyX;<br>
    gyroYSum = gyroYSum + GyY;<br>
    gyroZSum = gyroZSum + GyZ;

    accXSum = accXSum + AcX;<br>
    accYSum = accYSum + AcY;<br>
    accZSum = accZSum + AcZ;
    
    delay(2);
  }
  String gyroXAverage = String(gyroXSum/2000);<br>
  String gyroYAverage = String(gyroYSum/2000);<br>
  String gyroZAverage = String(gyroZSum/2000);

  String accXAverage = String(accXSum/2000);<br>
  String accYAverage = String(accYSum/2000);<br>
  String accZAverage = String(accZSum/2000);
  
  Serial.println("Average result:");<br>
  Serial.println("Gyro: (x,y,z):" + gyroXAverage + "  " + gyroYAverage + " " + gyroZAverage);<br>
  Serial.println("Acc: (x,y,z):" + accXAverage + "  " + accYAverage + " " + accZAverage);<br>
  Serial.println("Finish");<br>
  lcd.setCursor(0,0);<br>
  lcd.print("Finish");

  averageGyroX = gyroXSum/2000;<br>
  averageGyroY = gyroYSum/2000;<br>
  averageGyroZ = gyroZSum/2000;

  averageAccX = accXSum/2000;<br>
  averageAccY = accYSum/2000;<br>
  averageAccZ = accZSum/2000;

  lcd.clear();<br>
  lcd.setCursor(0,0);<br>
   lcd.print("Roll:");<br>
   lcd.setCursor(0,1);<br>
   lcd.print("Pitch:");<br>
  delay(1000);<br>
  }
  
void lcdSetup(){<br>
   lcd.begin(16,2);<br>
}
***

Personal code is in <b>bold</b>