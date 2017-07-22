The Crowtail- LED is designed for the beginners of Arduino. It is the best way to step into the Arduino from it's  I/O pins. The LED is the best choice to help you learn I/O pins.

![](https://www.elecrow.com/wiki/images/thumb/4/4f/Crowtail-LED1.JPG/400px-Crowtail-LED1.JPG)

Features:

Crowtail compatible interface;

3.3v / 5v Compatible;

8 mm LED.

Specifications:

Item	Description

LED Control Mode	Digital Pin of Arduino

Working Voltage	5V

Supply Mode	Crowtail Interface

Usage:

1.Connect the LED to Base Shield's digital port 5 with 3 pin Crowtail Cable.

2.Plug it onto the Arduino/Crowduino. Connect the board to PC using USB cable.

![](https://www.elecrow.com/wiki/images/thumb/0/02/Ledcontrol.jpg/600px-Ledcontrol.jpg)

3.Copy the demo code to your sketch, then upload to Arduino or Crowduino board.You will see the LED blink every second.

#define LED 5 //connect LED to digital pin5
void setup() {                
 // initialize the digital pin5 as an output.
 pinMode(LED, OUTPUT);     
}

void loop() {
 digitalWrite(LED, HIGH);   // set the LED on
 delay(500);               // for 500ms
 digitalWrite(LED, LOW);   // set the LED off
 delay(500);
}

4.Test result:

![](https://www.elecrow.com/wiki/images/thumb/9/93/LED_result1.jpg/500px-LED_result1.jpg)

![](https://www.elecrow.com/wiki/images/thumb/b/b5/LED_result2.jpg/500px-LED_result2.jpg)