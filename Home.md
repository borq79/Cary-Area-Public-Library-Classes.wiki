# Cary Area Public Library Arduino Project Github Repo

Welcome to the Cary Area Public Library Arduino Project! This is where all information will be posted regarding the projects. There will be several aspects to the project and this site contains all the information necessary to participate in the course(s).

The goal of this course, offered by the Cary Area Public Library, is to provide an introduction to the concept and application of microcontrollers, specifically the Arduino class of microcontrollers. It should be noted that the Cary Area Public Library is only responsible for providing the classroom and Arduino kits. The instruction and course material is provided by Ryan Brock, a Cary resident. Ryan is a volunteer and not an employee of the Library. Any views or opinions, etc. of Ryan Brock's do not necessary reflect the views and opinions of the Library.

## Parts List
* [Arduino Uno Rev 3](http://www.amazon.com/gp/product/B008GRTSV6?psc=1&redirect=true&ref_=oh_aui_search_detailpage)
* [Ethernet W5100 Shield](http://www.amazon.com/gp/product/B00AXVX5D0?psc=1&redirect=true&ref_=oh_aui_search_detailpage)
* [DHT11 Keyes Board](http://www.dxsoul.com/product/arduino-digital-temperature-humidity-sensor-module-901121350#.VosnjJMrLfC)

## What is an Arduino
Arudino is an Open Source prototyping microcontroller. The Arduino Uno (that we will use in this course) is based on the [ATmega328P](http://www.atmel.com/Images/doc8161.pdf). The Arduino is an 8-bit, 16 MHz, microcontroller that has 14 digital IO pins (6 can be PWM outputs), 6 analog inputs, USB, and a reset button. The Arduino is programmed using the [Arduino Programming Language](https://www.arduino.cc/en/Reference/HomePage) (based on Wiring). 

While the Arduino may have limited memory and operate at a relatively slow clock rate, it is great for applications that involve interfacing with external accessories such as motors, sensors, LEDs, networks, etc. There are also many add on boards (shields) that you can add that increase the functionality of the base Arduino.

Visit the [Arduino Playground](http://playground.arduino.cc/Projects/Ideas) to get started on any number of projects. There are projects of all varieties and levels of difficulty.

## Microcontrollers vs. Microprocessor
The Arduino is a microcontroller and not a microprocessor, but what does that mean? A microprocessor is a CPU that doesn't contain external RAM, storage, etc. A microcontoller, on the other hand, does have on-chip RAM, and some sort of storage such as ROM or Flash. Microprocessors tend to be for more general applications and are meant to be part of a larger architecture such as a PC or a Raspberry Pi that allow easily loading and executing multiple programs. Microcontrollers are typically designed for a single purpose and tend to be in closed systems where the program is flashed or burned to a ROM. The difference used to be more apparent, but the two concepts are blurring together more and more. As it stands, the Arduino is a microcontroller and the Raspberry Pi is a computer that houses an Arm-based microprocessor and it typically runs a Linux-kernel variant Operating System. Many projects can be done with either an Arduino or a Raspberry Pi, but some applications tend to be more suited to one or the other.

An Arduino, which isn't running any operating system, can only run a single program (unless you load an OS - which is itself a program). This may not sound very useful, but if you have a simple time sensitive application (driving a stepper motor or reading sensors at a specific interval) the Arduino is a great choice. If you have the need to load several programs and care less about them being 'real-time' your application may be better suited towards the Raspberry Pi (note that the OS has more to do with the 'real-time' aspect, but typically the Raspberry Pi is not loaded with a 'real-time' operating system).

Obviously cost is a factor to consider as well. The Arduino tends to be cheaper than the Raspberry Pi, but it really depends upon the form-factor and configuration. There are several variants of each product.

## Getting to Know your Arduino

## Different Arduino Models
[Arduino Product Line](https://www.arduino.cc/en/Main/Products)

## The Application Loop
There are two parts to the program (called a sketch) that you load onto the Arduino:

    setup()
    loop()

The setup() function is run once at the start of the program execution (e.g. when the Arduino is powered on or reset). It is used for global/static variable initialization, pin configuration/initialization, etc. 

The loop() is called after setup() and loops over and over again until the Arduino is reset or powered off. If you simply have a program that has a blank loop(), the program counter of the Arduino will just keep looping forever doing absolutely nothing - except maybe heat up the small area around it.

## Memory Management

### Global and Local Variable Space

## Hello World

## Loops and Conditionals

## The DHT11 Temperature and Humidity Sensor
[DHT11 Example Code on Github](https://github.com/adafruit/DHT-sensor-library/blob/master/examples/DHTtester/DHTtester.ino)

***

![DHT11 Wiring to the Arduino](https://chioszrobots.files.wordpress.com/2013/07/temperature-humidity-arduino-chiosz1.jpg?w=593)

## The W5100 Ethernet Shield
* [Arduino Ethernet Library](https://www.arduino.cc/en/Reference/Ethernet)
* [Example HTTP Request](https://www.arduino.cc/en/Tutorial/WebClient)

## Connecting to Twitter
[Arduino Twitter Application](http://arduino-tweet.appspot.com/)

## Putting it All Together
[Arduino String Library](https://www.arduino.cc/en/Reference/StringObject)