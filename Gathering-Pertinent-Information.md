# Existing solution and DIY projects

##  1. AUTOMATIC TITRATING MACHINE

This is a process that first semester Chemistry students are all too familiar with. You place an erlenmeyer flask or beaker containing a known volume of an acid with an unknown pH with a little indicator like phenolphthalein under a burette containing a strong base with a known molarity or pH. Slowly you drip the base into the acid, mixing it frequently until the indicator just turns pink. At that point, you can use the known pH of your base, and the amounts of acid and base used in your reaction to calculate the original pH or molarity of your acid.

Frankly, we chose this project simply because we had a group consisting of an Electrical Engineer, a Chemical Engineer, a Mechanical Engineer, and a Computer Science major. We wanted to make sure that everyone learned something new!

As you can see from the intro pic, we got it working, so wanted to share it with you, in case you were crazy enough to want to build one!

## Step 1: Parts List

Here is the parts list that will be needed to complete this. You will obviously need some basic tools for working with plastics if you want to build the housing, and be able to do some basic soldering for the electronics (although this can, for the most part be built one a breadboard should you want to try that first).

Please keep in mind that we've never built one of these before, so our parts list may differ from yours, but this should give you a basic idea of what we used to build our titration machine.


## Step 2: So What Is the Principle Under Which We're Working Here?

![](https://cdn.instructables.com/FAM/OFUY/I98BJWKN/FAMOFUYI98BJWKN.LARGE.jpg?auto=webp&frame=1&fit=bounds)![](https://cdn.instructables.com/FX1/72PM/I98BJWLH/FX172PMI98BJWLH.LARGE.jpg?auto=webp&frame=1&fit=bounds)


So how does all of this work anyways?

We chose to use the principle that light, when traveling through a clear fluid will have a fixed (or nearly fixed) intensity that can be measured. When the indicator changes color, some of the light is obscured and no longer passes through the base/acid mixture.

If we can mix the fluid at that point and the light remains obscured, we have reached titration (at least reached, as we found...).


## Step 3: Let's Build Something: Here's the Arduino Circuit.


![](https://cdn.instructables.com/FC5/4ANA/I98BJL8U/FC54ANAI98BJL8U.LARGE.jpg?auto=webp&frame=1&width=734&fit=bounds)

So there are a couple of pieces to this circuit that are in play, so let me see if I can explain them.

First, in the bottom right of the circuit, we put a basic 9V barrel jack on our board. Be sure to get one that is compatible with a breadboard if you intend to use it that way!

Combined with that will be the 9V, 1.5A power supply that we used to power everything. This will provide all power to the 2 motors (the mixer and the liquid pump) as well as the LED that provides our light and the light sensor.

Moving up on the right just a hair, we've built a very rudimentary linear voltage regulator circuit. This provides +5V to the left side of the circuit ( the LED and sensor). There are quite a few diagrams online on how to set these up. If you aren't interested in doing this, just power the +5V items from the +5V on your Arduino. Just make sure that you are careful about separating the power into +9V for the pump/mixer motors and +5V for the LED/Sensor arrays. Note that I used a TO220 form factor 7805 (L7805CV) component and added a heat sink, since it can get hot enough to burn up without one.

The two circuit components at the top right are MOSFET circuits (IRF520). Using these we are able to rapidly switch the motor on/off and simulate reduced voltage conditions, using the PWM settings on the Arduino. We drove both of the motors from PWM ports (5,6 in our case).

To the middle left, we setup the light sensor(LX1972). Be sure to give yourself long leads on both the light sensor and LED, because you will be moving these around to find that sweet where the LED gives maximum illumination. This will be read from an analog input on the Arduino (A0 in our design).

Finally, the LED is setup on the bottom right of the diagram. It is simply an always on design.

Words of Caution:

Analog components can be tricky. 1) Be sure you know what lead needs to be positive and what lead needs to be connected to ground. 2) Most of the LEDs we used were optimized for 3.6V, hence the 220 Ohm resistor. The sensor needed a 10K resistor to cleanup the signal a bit. Don't run analog components without adding the correct resistor. They're not expensive, but it can be a bit disheartening to have to replace burned up LEDs and sensors.

## Step 4: Now Some Coding!
Coding is most important part of this project. Hence, Learning the arduino coding and writing the program as per the requirement is a considerable aspect.

## Step 5: Building the Stirring Mixer and Pump
You can see from the earlier design that the mixer is just treated as a PWM motor as far as the arduino is concerned. We simply used a standard 80mm computer case fan and attached a neodymium magnet to it that had N/S polarity to the sides of the magnet. This was oriented on the top center of the fan and connected to our MOSFET circuit providing +9V.

The pump was simply a peristaltic pump that was purchased and connected to the acid and base receptacles by a long strand of silicone tubing. It is powered by the second MOSFET circuit providing +9V.

## Step 6: Housing Considerations

In the final design, the light sensor and LED were moved so that the light shined directly UP through the bottom of the beaker and was sensed above the acid/base solution. Just be sure to protect the sensor electronics from being splashed! That will short out your sensor.

## Step 7: In the End...
Finally, our model was ready and it worked properly....!
# 2.AUTOMATIC POTENTIOMETRIC TITRATOR
![](http://www.spectralabinstruments.com/img/portfolio/titrators_small.jpg)

## Description
We offer range of Automated Laboratory Titrators. Automated Titrator is an essential analytical instrument for quality control and chemical analysis. Both Potentiometric Titrators & Karl Fischer Titrators are important laboratory instruments. All Spectralab titrators are compact titrators & are capable of detecting multiple equivalence points.

The automatic Potentiometric Titrator is useful for titration types such as Acid base titrations, Non-aqueous titrations, Redox titrations, Argentometric titrations, Precipitation titrations, Complexometric titrations, pH stat titrations, Enzymatic titrations, EDTA titrations, TAN/TBN titrations, diazotization titrations etc. With these facilities it can work as acid base titrator, Redox titrator, Argentometric titrator, Precipitation titrator, Complexometric titrator, pH stat titrator, Enzymatic titrator, EDTA titrator, TAN/TBN titrator, diazotization titrator etc.


##  Applications Industry
Chemical, Pharma, Dairy, Biotechnology, Fertilizer, Petrochemicals, Waters, Dyes, Paints, Food & Beverage , oil , distilleries, cosmetics, steel etc.


 ## Titration Type
Acid base titrations, Non-aqueous titrations, Redox titrations, Argentometric titrations, Precipitation titrations, Complexometric titrations, Enzymatic titrations, EDTA titrations, TAN/TBN titrations etc.


 ## Facilities
Blank, back titration, 4 modes, 3 methods, optional KF, optional pH stats, interchangeable burette, several result units, store 51 user methods, store 10 formulae in sample mode & 3 formulae in Normality mode, Normality transfer to sample mode, standard deviation, Linearity , 10 reports stored, Graphics


 ## Features
Versatile, Advanced Microcontroller, user friendly, powerful, GLP Compliance, CFR 21 PART 11, Complaint IQ, OQ, PQ, Calibration, Traceability, PC Connectivity, Result on display, Printer, Corrosion resistant fiber body.


 ## Reports
Burette factor, start criteria, stop criteria, Dilution factor, Titration no. Date & Time, Instrument Sr,No. Organisation Name, Vast data points, 11 end points, Statistics, Standard Deviation, Relative std, Deviation, Linearity, ml/ time curve, reaction kinetics, “S” / Derivative Curve.

# 3.Automated titration machine
![](https://cdn.instructables.com/FGX/J03G/IIAMC4BW/FGXJ03GIIAMC4BW.LARGE.jpg?auto=webp&frame=1&fit=bounds)
## Step 1: Materials
![](https://cdn.instructables.com/FKT/JOWM/IIAMC4NR/FKTJOWMIIAMC4NR.LARGE.jpg?auto=webp&frame=1&fit=bounds)
![](https://cdn.instructables.com/FLV/HB5F/IIAMC4NS/FLVHB5FIIAMC4NS.LARGE.jpg?auto=webp&frame=1&crop=3:2&width=413&fit=bounds)

|Slno|Component|Cost|
|---|-----------|----|
|1.|Arduino|800|
|2.|Steppermotor|120|
|3.|Steppermotor driver|80|
|4.|DC Motor|160|
|5.|Servo motor|95|
|6.|Color sensor|250|
|7.|Materials required for casing|400|
## Step 2: Assembly
![](https://cdn.instructables.com/FBQ/DJTT/IHXTHJBD/FBQDJTTIHXTHJBD.LARGE.jpg?auto=webp&frame=1&fit=bounds)
Electronics:
Connect the steppermotor with the motorcontroller to the Arduino according to the picture above.

Syringe:
Attach the steppermotor to the syringe in such a way that every rotation moves the syringe a little bit. (see 2nd picture)

casing:
You can make the casing however you want. We chose for aluminum with acrylic plates on the sides.
## Step 3: Programming
To program the steppermotor and the LCD with the buttons you need two pieces of code.

I put them in seperately and also combined them into a simple example program to show how you can use the code. The example program makes the steppermotor start running if you press the right button and will stop running if you press the left button. It will also show "running" on the LCD screen while the motor is running.

# Components required for our project

## 1.Arduino UNO
Arduino Uno is a microcontroller board based on the ATmega328P (datasheet). It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz quartz crystal, a USB connection, a power jack, an ICSP header and a reset button. It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started.. You can tinker with your UNO without worring too much about doing something wrong, worst case scenario you can replace the chip for a few dollars and start over again. "Uno" means one in Italian and was chosen to mark the release of Arduino Software (IDE) 1.0. The Uno board and version 1.0 of Arduino Software (IDE) were the reference versions of Arduino, now evolved to newer releases. The Uno board is the first in a series of USB Arduino boards, and the reference model for the Arduino platform; for an extensive list of current, past or outdated boards see the Arduino index of boards. You can find here your board warranty informations.

![](https://store-cdn.arduino.cc/usa/catalog/product/cache/1/image/500x375/f8876a31b63532bbba4e781c30024a0a/a/0/a000066_iso_5.jpg)



## 2.DC motor
A DC motor is any of a class of rotary electrical machines that converts direct current electrical energy into mechanical energy. The most common types rely on the forces produced by magnetic fields. Nearly all types of DC motors have some internal mechanism, either electromechanical or electronic, to periodically change the direction of current in part of the motor.

DC motors were the first form of motor widely used, as they could be powered from existing direct-current lighting power distribution systems. A DC motor's speed can be controlled over a wide range, using either a variable supply voltage or by changing the strength of current in its field windings. Small DC motors are used in tools, toys, and appliances. The universal motor can operate on direct current but is a lightweight brushed motor used for portable power tools and appliances. Larger DC motors are currently used in propulsion of electric vehicles, elevator and hoists, and in drives for steel rolling mills. The advent of power electronics has made replacement of DC motors with AC motors possible in many applications.
![](https://img.favpng.com/0/10/11/dc-motor-electric-motor-electricity-direct-current-motor-controller-png-favpng-3Jx4YNpFbiHHU6Z0X2LA3qJ8N.jpg)


## 3.Stepper motor


A stepper motor, also known as step motor or stepping motor, is a brushless DC electric motor that divides a full rotation into a number of equal steps. The motor's position can then be commanded to move and hold at one of these steps without any position sensor for feedback (an open-loop controller), as long as the motor is carefully sized to the application in respect to torque and speed.

Switched reluctance motors are very large stepping motors with a reduced pole count, and generally are closed-loop commutated.

![](https://rukminim1.flixcart.com/image/704/704/jdj4k280/learning-toy/g/y/s/stepper-motor-5v-robocraze-original-imaf28g3ce6xysar.jpeg?q=70)

## 4.Servo motor
A servomotor is a rotary actuator or linear actuator that allows for precise control of angular or linear position, velocity and acceleration.[1] It consists of a suitable motor coupled to a sensor for position feedback. It also requires a relatively sophisticated controller, often a dedicated module designed specifically for use with servomotors.

Servomotors are not a specific class of motor, although the term servomotor is often used to refer to a motor suitable for use in a closed-loop control system.
![](https://circuitdigest.com/sites/default/files/field/image/Servo-Motor.jpg)



## 5.Burette
Definition of burette
: a graduated glass tube with a small aperture and stopcock for delivering measured quantities of liquid or for measuring the liquid or gas received or discharged

![](https://assets.fishersci.com/TFS-Assets/CCG/product-images/12401567_GRP_A.JPG-650.jpg)

## 6.Burette stand

![](https://5.imimg.com/data5/KH/RR/MY-16654292/burette-stand-500x500.jpg)

## 7.Conical flask or beaker
![](https://images-na.ssl-images-amazon.com/images/I/21S8QQp-0BL.jpg)
![](https://5.imimg.com/data5/XN/AD/MY-27173992/500ml-glass-beakers-500x500.jpg)
## 8.Color sensor

![](https://lh4.googleusercontent.com/proxy/cNw2zxyvNjPjjE4x3MT4X4pGzGiCf0fAHf9F2Tl28k_baCdD50X0uINeODx5lP7HXU7pIN6Gekvo3L-nkYAulYoV1S7CFzy_)

## 9.Buzzer

![](https://cdn11.bigcommerce.com/s-3fd3md1ghs/images/stencil/1280x1280/products/27453/8392/MB27A__68473.1561069479.jpg?c=2&imbypass=on)


## 10.Jumper wire

![](https://images-na.ssl-images-amazon.com/images/I/81iaEqYHO2L._SL1500_.jpg)


## 11.Relay module

![](https://i1.wp.com/centrado-tech.com/wp-content/uploads/2019/09/I-j-Relay-Module-5V-10A-2-Channel-Relay-Module.jpg?fit=650%2C650&ssl=1)

## 12.Stepper motor driver

Stepper motors enable accurate positioning with ease. They are used in various types of equipment for accurate rotation angle and speed control using pulse signals. Stepper motors generate high torque with a compact body, and are ideal for quick acceleration and response. Stepper motors also hold their position at stop, due to their mechanical design. Stepper motor solutions consist of a driver (takes pulse signals in and converts them to motor motion) and a stepper motor.

![](https://www.makerfabs.com/image/cache/makerfabs/ULN2003%20Stepper%20Motor%20Driver/ULN2003%20Stepper%20Motor%20Driver_1-1000x750.jpg)
|Slno|Components or parts|
1.Arduino UNO
2.DC motor
3.Stepper motor
4.Servo motor
5.Color sensor
6.Buzzer
7.Jumper wire
8.Relay module
9.Stepper motor driver

# Reference links:
https://www.instructables.com/id/Automated-Titration-Machine/

https://www.youtube.com/watch?v=HBcFbGW2SN0

https://www.youtube.com/watch?v=OcXeSKKMRf0

https://www.youtube.com/watch?v=fPWrMjWLp9U

https://www.arduino.cc/en/guide/introduction

https://www.youtube.com/watch?v=1R3fqSFCAjM

https://www.youtube.com/watch?v=YyBg-mhZsEA&feature=youtu.be

https://www.youtube.com/watch?v=g5z6EaT46iA&feature=youtu.be

https://www.youtube.com/watch?v=TgceFVkTrR4&feature=youtu.be

https://www.youtube.com/watch?v=CdVVoIOWFUg&feature=youtu.be

https://www.youtube.com/watch?v=2FpxtP_Uqrw&feature=youtu.be





