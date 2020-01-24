# • Gathering Pertinent Information 
## Existing solutions to the problem:
## Plotters(Pen Head):
![](https://www.esko.com/-/media/Esko/Images/2019/Solutions/Digital-cutting-plotter/Kongsberg-X20-flexi-head-kiss-cut-Pen-tool-updated.ashx?h=549&w=671)

A plotter is a graphics printer that draws images with ink pens. Plotters actually draw point-to-point lines directly from vector graphics files. The plotter was the first computer output device that could print graphics as well as accommodate full-size engineering and architectural drawings. Using multiple colored pens, plotters were also able to print in color long before inkjet printers became an alternative
## DIY projects:
![](https://www.creativitybuzz.org/wp-content/uploads/2018/08/Webp.net-compress-image-2.jpg)


Homework Writing Machine

Fig 3: Homwork Writing Machine
https://www.creativitybuzz.org/how-to-make-homework-writing-machine/

Homework writing machine is automatic writing machine use for the typing any type of text and drawing any design on paper. Homework writing machine is working like a CNC machine. This Machine is working on 3 axis (X, Y, Z). This three axis motion is given by stepper motor and servo motor.

Tools to be used
Drill machine
Screw Driver
Computer / Laptop
Glue gun
Materials Required
2 PCs Nema 17 Stepper motor
Arduino Uno R 3
Expansion Board A 4988 Driver
MG90S Metal Gear Servo
12 v to 36 v DC Cell or battery
Pencil
Ball pen
Screw
Steps to be followed
Step 1: Making Wooden Frame


Fig 4: Wooden Frame
Take piece of wooden ply and make frame for X and Y axis gantry. As per above picture cut and drilled wooden ply and stick together with the help of glue gun.

Step 2: Making X-Axis Gantry


Fig 5: X-Axis Gantry
Insert the stepper motor in the hole of wooden frame. As per above picture insert screw and pencil inside the hole. This screw is provide the sliding movement to pen so we can draw anything with the help of this machine.

Step 3: Join X-Axis and Y-Axis Gantry together


Fig 6: Join X-Axis & Y-Axis Gantry
We need to make two same gantry X and Y. Now Stick X gantry to Y gantry as per above picture. After that your machine is ready to work in XY horizontal surface. Now we require to make z axis for pen movement. This was done by servo motor.

Step 4: Connect the Servo Motor to the Gantry


Fig 7: Adding servo motor
Take glue gun and apply on X axis gantry as per picture. Stick servo motor on X axis gantry as per Picture (Shaft of servo motor should be outside).

Step 5: Flexible pen making


Fig 8: Pen making
To make z axis we need that pen must be flexible to up and down.

Open your pen.
Cut top end of refill(1 cm).
Take spring of any other pen.
Mount this Spring on top end of refill.
Take some length of sewing thread and bind this thread on refill.
Make hole on pen case and close this pen.
Step 6: Connect Pen


Fig 9: Pen Connection
Take glue gun and apply on servo motor bigger side of shaft. The flexible-nib pen is mounted on a servo motor which rotates the tip onto the writing surface. Bind Thread on servo motor shaft as per pic.

Step 7: Wiring of all components


Fig 10: Circuit connections
Place 12 Volt DC Battery on Back side of XY axis Gantry.
Place Combination of all circuit (2 PCs Stepper Motor Driver with heat sink , Expansion Board A4988 Driver , Arduino Uno R3) On Back side of this 12 volt battery
Connect 12 volt dc battery as positive(+) and negative(-) connector.
Attach X and Y axes Stepper motor on Expansion Board A4988 Driver as per circuit diagram.
Connect servo motor as per circuit diagram.
Step 8: BEN-BOX Software Configuration


Fig 11: Software Configuration
Download ben box software on your computer and connect this with USB connector.
Open Software
Connect USB Plug
On Update Firmware select COM (3,4 OR 5). and browse firmware from downloaded software
Select all Value of software as per all pic
OUTPUT


Fig 12: Final output
VERTICAL DRAWING BOT

Fig 1: VERTICAL DRAWING BOT
https://www.hackster.io/mertarduino/make-arduino-xy-plotter-drawing-robot-polargraph-b4fe36/

With Drawing Robot you can draw images on wall, panel or A4 paper. You can print pictures or print text.

Tools to be used
Drill Machine
Screw Driver
computer/Laptop
Glue Gun
Materials
Arduino Board
L293D motor shield
L293D motor driver IC
Nema17 stepper motor
Servo Motor
GT2 pulley 16 teeth
GT2 Rubber belt
Adapter Supply
Jumper wire
Lead weights
3-D model
Machine Drawing Area
Remember that your machine size is NOT the same as your surface siz.
Your PAGE or drawing AREA size will be smaller.
Machine Width: This is the distance between two closest points on the sprockets (between two pulleys).
Machine Height: This is the distance from the sprocket axis to bottom of your drawing (board) area.
Home Point: This is a magic point marked on the centerline, exactly 120mm (12cm) down from the top edge of your machine.
Keep the dimensions of your machine. We will use these values in the software section.
Define first settings-Machine dimesions
Open Processing. Then open polargraphcontroller (file -> sketchbook -> polargraphcontroller)
Run the program by pressing the Run button.
Enter the Setup section from the tool bar.
Adjust the size between two pulleys on the Machine Width
Adjust the Machine Height (height between the pulleyand the end of the panel)
After machine dimensions, adjust the size the area you will draw. (If ou will draw on an A4 paper, set the A4 size.)
Then, first clicthe Center Page and then set the Page Pos Y value 120.
Secondly click Center Home Point and set Home Pos Y value 120.
Stepper motor and pulley settings
Set the MM Per Rev value according to the pulley and belt you are using. For example, if the belt is GT2 the lue is 2mm. If the pulley has 16 teeth, 2x16 = 32mm. So, the belt will advance 2mm each turn.
Adjust Steps Per Rev according to the stepper motor type. For example, if te step angle of the used stepper motor is 1.8 degrees the value is 200 steps. This value is adjust to 400 because dual motor is used.
Servo motor settings
Pen Up Position and Pen Down Position values are the operating angle of the servo motor.
Click Serial Port and select Arduino's port from the list of connected devices.
When the correct port is selected, the 'No Serial Connection' display will turn GREEN and the port number to which it is CONNECTED will be displayed.
Click on 'Command Queue' and command transmission is activated.
Click Upload Lift Range, then click Test Lift Range and test the servo motor angle.
Last Settings - Upload vector image and start the print
Save your setting. Load your setting every time you turn on the program.
Click the Input tab and switch to the main screen of the program.
Then we will anually set the gondola for 'Set Home' manually. Move the gondola by manually and move it to the previously defined home point. The gondola must be adjusted this way before each drawing before clicking 'Set Home'.
After this adjustment is done, Set Home and Set Pen Position are clicked.
Click Set Area to specify your drawing are. Then click Set Frame to Area to make all necessary settings for drawing.
Draw Vector
Find any vector drawing image. Convert image to the SVG format from any converter platform.
After select Load Vector from program. Adjust image size with Resize Vector. Move the image to the desired area with Move Vector. Then adjust the area to be printed with Select Area and Set Frame to Area.
Finally, click the Draw Vector command to start the machine.
## All components & sub-components do you feel are needed for your project? List out each component with details you have found out (details can include working principle, constructions, interaction aspects):
### 
|Sl.no|Components/parts used|Mechanism/principle identified|Links|
|--|--|--|--|
|1.|PCs Ne-ma stepper motors|A stepper motor, also known as step motor or stepping motor, is a brushless DC electric motor that divides a full rotation into a number of equal steps. The motor's position can then be commanded to move and hold at one of these steps without any position sensor for feedback (an open-loop controller), as long as the motor is carefully sized to the application in respect to torque and speed.|https://en.wikipedia.org/wiki/Stepper_motor  https://www.youtube.com/watch?v=eyqwLiowZiU|
|2.|Arduino Uno R3|The Arduino Uno is an open-source microcontroller board based on the Microchip ATmega328P microcontroller and developed by Arduino.cc. The board is equipped with sets of digital and analog input/output (I/O) pins that may be interfaced to various expansion boards (shields) and other circuits|https://en.wikipedia.org/wiki/Arduino_Uno|
|3.|Expansion board A4988 Driver|A4988 Driver CNC Shield Expansion Board for Arduino is an Arduino shield which controls four stepper motors by using four A4988 stepper motor driver boards. The board’s pinout is compatible with open source CNC control firmware Grbl. While the pinout makes it possible for the board to be used as an Arduino shield, the board can also be controlled by external signals using the parallel male headers to drive the stepper motors|https://en.wikipedia.org/wiki/Arduino_Uno|
|4.|Mg 90s Metal Gear Servo|This is a micro size servo motor metal gears. Metal gears provide strength/torque at the cost of higher weight and quicker wear-out. This servo motor gives stall torque of 1.8 Kg.cm at 4.8V and 2.2 Kg.cm at 6V. This is a good contender for small RC toys and robots.|https://circuitdigest.com/article/servo-motor-basics|
|5.|36V Battery|Provides the power required to run the machine.||

## Direct Solutions:
## Industrial Printers
![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQfgxTDQ2B42ZICXflF1hYTYgiJSL2zUpSp0DTXx-rjubEVq4vU)

Industrial Digital Printers can be divided into a variety of different categories. As the industry becomes more mature, and the number of manufacturers increases, the line between the broad descriptions becomes less defined.

Digital Printers are sometimes erroneously referred to as being “Digital Printing Presses”. The term Printing Press refers to the nature of the process, in which there is contact between the system that applies the ink to the substrate and substrate that the ink is pressed onto. Digital Printers however are non-impact printing processes; to print, a devices “fires” drops of ink from the print heads onto the substrate.
## Cost Estimation:
|Sl.no|Components|Cost|
|--|--|--|
|1.|PCs Ne-ma stepper motors|2*955|
|2.|Arduino Uno R3|420|
|3.|Expansion board A4988 Driver|206|
|4.|Mg 90s Metal Gear Servo|349|
|5.|36V Battery|499|
|6.|Adhesive, Nut and Bolt, Holder ,Zip Tie, Plane ,Shaft pencil+ Marker + Pen +…|600|
|Total|--|Rs 4000|