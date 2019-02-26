# Lab-5-The Brain
# By: Payton Suellentrop, Kennedy Krieg, Courtney Conklin
# Summary 
The goals of this lab were to successfully design a circuit that has the voltage output proportional to the light intensity, properly read the output using the Arduino, and detecting the difference in lighting intensity by using Arduino. 
# Materials
- Computer/Laptop 
- Breadboard 
- Wires
- 220 Ohm resistor and a 10 KOhm resistor
- LED
- 10 KOhm Potentiometer 
- Push Button 
# Assembly Procedure 
1. Connect the Arduino to the computer and open the Arduino program. 
2. Open the blink program, go to Basics and then Blink, and download it to Arduino. Follow the schematic on the Arduino website to construct the circuit with the LED and the 220 Ohm resistor. 
3. Follow the link to the Analog Read Serial page on Arduino.com and follow to schematic provided to connect the hardware correctly by using the 10 Kohm potentiometer. 
4. Open the Analog Read Serial, go to basics then Analog Read Serial, sample program and run it on Arduino. 
5. Modify the Analog Read Serial code to display volts on the serial output instead of A/D counts. 
6. Change the program to read A1 instead of A0 and move the potentiometer by altering the code on Arduino. 
7. Modify the program once more to get it to read both A1 and A0. This requires 2 potentiometers. 
8. Follow the link to the Digital Read Serial, go to basics then Digital Read Serial, page on Arduino.com and connect the hardware accordingly by following the schematic provided on the page and by using a 10 Kohm resistor. 
9. Open the Digital Read Serial program on Arduino and run the code. 
10. Modify this program to control an LED. Decide on the logic used; Is the LED only on when the button is held or does each button press change the LED from on to off? 
11. Follow the link to the Analog In Out Serial on the Arduino page and follow the schematic to properly set up the circuit while including a potentiometer, an LED, and a 220 Ohm resistor. 
12. Download the Analog In Out Serial on Arduino and Run the program. 
# Test Equipment 
- Arduino 
# Test Results 
Blink:

![](http://i350.photobucket.com/albums/q405/kkr244/blink%20schematic_zpsipiilgyk.jpg)

![](http://i350.photobucket.com/albums/q405/kkr244/blink%20code_zps0acognr5.jpg)

Analog Read Serial:

![](http://i350.photobucket.com/albums/q405/kkr244/analog%20read%20serial%20schematic_zpseujm9axl.jpg)

Part 4:

![](http://i350.photobucket.com/albums/q405/kkr244/part%204_zpsxgvdjkbg.jpg)

Part 5:
A0 to A1

![](http://i350.photobucket.com/albums/q405/kkr244/part%205_zpspwmh2whc.jpg)

Both A0 and A1

![](http://i350.photobucket.com/albums/q405/kkr244/part%205-3_zpssick0fw0.png)

Digital Read Serial:

![](http://i350.photobucket.com/albums/q405/kkr244/digital%20read%20serial%20schematic_zpsvtav0hyq.jpg)

Part 7:

![](http://i350.photobucket.com/albums/q405/kkr244/part%207_zpswjtvww6y.jpg)

Analog In, Out Serial:

![](http://i350.photobucket.com/albums/q405/kkr244/analog%20in%20out%20serial%20schematic_zpsu7rrelqw.jpg)

Part 8:

![](http://i350.photobucket.com/albums/q405/kkr244/part%208_zpsgzfwjqzv.jpg)

# Discussion 
1. Declarations declares where the LED is connected into the Arduino board and how to control it. Setup runs once you press reset or power the board. Loop runs over and over again forever. 
2. Blink program shows the simplest thing you can do with an Arduino; it blinks the onboard LED. Analog Read Serial shows how to read an analog input from the board by using a potentiometer. When voltage goes through a potentiometer and then goes into an analog input on the Arduino board, the resistance that is produced by the potentiometer can be measured. The connection between Arduino and the computer allows the state of the potentiometer to be monitored. Digital Read Serial shows how to monitor the state of a switch once a serial connection is made between the computer and the Arduino. Analog In Out Serial shows how to read an analog input pin and use the result to set a pulse width modulation of an output pin to dim or brighten the LED. The values are then printed on the Arduino software on the computer. 
INCLUDE IMAGES OF THE SCHEMATICS FROM ARDUINO.COM FOR EACH PART AND CITE ALL IMAGES. 
3. Modified code snippets: 
-changing it to volts changed the display from 1032 to 0-5
-changing it to A1 instead of A0 
-changing the program to read A0 and A1- both numbers displayed are between 0-5, both numbers increased when the potentiometer was turned, 3.29 and 0.29 to 3.28 and 1.45
INCLUDE IMAGES OF THE CODE AND MODIFIED CODE
4. Modified Digital Logic- press and hold button and the LED turns on. This was completed by making 2 circuits with the Arduino and breadboard. 


# Sources
Blink Schematic:
Arduino - Introduction, www.arduino.cc/en/Tutorial/Blink. 
Analog Read Serial Schematic:
Arduino - Introduction, www.arduino.cc/en/Tutorial/AnalogReadSerial. 
Digital Read Serial Schematic:
Arduino - Introduction, www.arduino.cc/en/Tutorial/DigitalReadSerial. 
Analog In, Out Serial:
Arduino - Introduction, www.arduino.cc/en/Tutorial/AnalogInOutSerial. 