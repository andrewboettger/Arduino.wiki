# About
This is my first venture into the world of C and microcontrollers, and after playing with LED's and breadboards for a bit decided to make this my first project.

# What is it?
This project is a timer that utilizes a seven segment LED display and a small speaker. It counts from 9 to 0, and when it reaches 0 an alarm goes off. It repeats infinitely. In a future project I will try to implement this with a button alongside a larger project.

# Design
To ensure the safety of the components and the arduino, I used 1kOhm resistors in front of the LED inputs and a 200 Ohm resistor for the speaker. Each is connected to a common ground.

# Media
![](http://i60.tinypic.com/net6w0.jpg)
![](http://i62.tinypic.com/o8tr9s.jpg)

#Code
```
byte seven_seg_digits[10][7] = { 
{ 1,1,1,1,1,1,0 },  // = 0
{ 0,1,1,0,0,0,0 },  // = 1
{ 1,1,0,1,1,0,1 },  // = 2
{ 1,1,1,1,0,0,1 },  // = 3
{ 0,1,1,0,0,1,1 },  // = 4
{ 1,0,1,1,0,1,1 },  // = 5
{ 1,0,1,1,1,1,1 },  // = 6
{ 1,1,1,0,0,0,0 },  // = 7
{ 1,1,1,1,1,1,1 },  // = 8
{ 1,1,1,0,0,1,1 }   // = 9
                    };

void setup() {  
  pinMode(0, OUTPUT);
  pinMode(2, OUTPUT);   
  pinMode(3, OUTPUT);
  pinMode(4, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(7, OUTPUT);
  pinMode(8, OUTPUT);
 }

void sevenSegWrite(byte digit) {
  byte pin = 2;
  for (byte segCount = 0; segCount < 7; ++segCount) {
    digitalWrite(pin, seven_seg_digits[digit][segCount]);
    ++pin;
  }
}

void speaker(){
  for (byte count = 0; count < 10; ++count)
  { 
    tone(0, 1000, 50);
    analogWrite(10, 255);
    delay(100);
    analogWrite(10, 0);
    noTone(0);
  }
  delay(100);
}

void loop() {
   for (byte count = 10; count > 0; --count) {
   delay(1000);
   sevenSegWrite(count - 1); 
   }
    speaker();   
}
```
