## Functional Specifications:
|Sl NO|Function|Specification|
|--|--|--|
|1.|Draw various designs|It can draw any design,image,sketch. The software converts any input to a vector and draw it. Conversion may not be effective so an vector input of the design is recommended.|
|2.|Machine should indicate on and off status|We use the build in LED in the arduino to indicate on/off status, also the connection and working is further confirmed in polargraph software|
|3.|Navigate through x&y axes|Motion through the axes is achieved through applying different tension on left and right belts.The maximum torque required is 0.26 kg-cm for motion of axis. To move X & Y Axes we will be using 28BYJ48 Stepper motor having a torque of 0.3 kg-cm. The power transmission used is Belt Drive. The Pulleys used are 16 teeth GT2 6 mm Pulley and 7 mm Idler Pulley both having 5 mm bore. Belt used is GT2 timing belt having a pitch of 2 mm.|
|4.|Interface with the user through software installed on the computing device|All the machine settings, image processing, conversion and all sort of interfaces are done through polargraph software |
|5.|Should have a adjustable pen holder|We have used a screw type pen holder(similar to the one on compass drawing tool), which can hold pen sizes from 5mm dia to 1.5 mm, drawing with different pen sizes can further be controlled on the software|
|6.|Prompt the users before starting the drawing process|Users can see a preview of the design before it is drawn, user can adjust it, modify it, and after confirmation can begin the drawing process |
|7.|Should be able to stand firmly and independently of the drawing surface|We have build it such that it can stand on its own independently without attaching and taking support of the drawing surface. Entire machine stands on foot firmly. |
|8.|Machine should give real time depiction of drawing process|Users can see the real time depiction of the drawing process on the screen in the software|
|9.|Machine should indicate completion of drawing process|Completion of drawing process is indicated as end of all commands in queue. User can also program it to return home when the drawing is complete. |

