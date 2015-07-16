#Setting Up Tapsterbot

##Components:

![Tapsterbot](http://i.imgur.com/qOL44Vp.jpg) 

One pre-assembled Tapsterbot

![Arms and stylus holder](http://i.imgur.com/FXPwi3c.jpg)

Six arms (ball bearings attached) and one end effector with stylus

![Alligator Clip](http://i.imgur.com/17VqlWr.jpg)

One alligator clip

![USB Cable](http://i.imgur.com/IXE2F9g.jpg)

One USB cable

![Power supply](http://i.imgur.com/CfClC5Q.jpg)

One power supply (design may vary)

[The Arduino IDE](https://www.arduino.cc/en/Main/Software)
_______________

###Step 1: Attach the arms

Attaching the arms is simple. Connect the ball bearings on one end of the arm (it doesn't matter which end) to the arm holder mounted on top of the robot.

![Attaching the arms](http://i.imgur.com/XwKSz11.jpg)

###Step 2: Attach the end effector

The next step is to attach the end effector to the arms. Make sure that the screw in the end effector is aligned with the Tapster logo, and connect the ball bearings on the other end of the arms to the magnets in the end effector. The stylus tip should be pointing down.

![End effector attachment -- screw location in red](http://i.imgur.com/mXg0YiU.jpg)

###Step 3: Attach the alligator clip

The third step is to attach the alligator clip. First, plug one end into the ground on the daughter board.

![Plugging in ground](http://i.imgur.com/9KqgJdt.jpg)

Then clip the other end to the top of the stylus.

![Clipping](http://i.imgur.com/XXM0EHf.jpg)

This allows the stylus to function properly -- without it, most screens would not recognize Tapsterbot's tapping.

###Step 4: Plug everything in

Plug the Type B USB connector (the rounder one) into the back of the Arduino motherboard. Plug the Type A connector (the rectangular one) into your computer.

![USB](http://i.imgur.com/V4qxN9L.jpg)

Then, plug the power supply's barrel plug into the back of the motherboard, and plug the other end into an outlet.

![Power](http://i.imgur.com/tncyHIV.jpg)

If everything is working properly, you should see some lights come on.

![Success](http://i.imgur.com/UaIF1zU.jpg)

_________________

##Loading Firmata

###Step 1: Download and install the Arduino IDE

Set-up is straightforward. The IDE is found [here](https://www.arduino.cc/en/Main/Software).

###Step 2: Connect to the board

Go to Tools > Port and select the port that the board is connected to. If no port appears, the device drivers may still be installing, and you'll have to wait for them to finish.

![Ports](http://puu.sh/j1yJb/93f394adc5.png)

###Step 3: Check that the board is working

To ensure that the board is working, run a simple Blink sketch. This is found in File > Examples > 01. Basics. Load the sketch and upload it to the board (File > Upload).

![Blink](http://puu.sh/j1yQe/44846cd20b.png)

You should be able to see the yellow LED on the motherboard blinking on and off every second.

Optional step: Modify the time interval, re-upload the sketch, and check to see that the board is now blinking at a different rate. 

###Step 4: Upload Firmata

Open up the StandardFirmata sketch (File > Examples > Firmata) and upload it to the board. 

![Firmata](http://puu.sh/j1zi7/f2184ffdd2.png)

Firmata allows us to more easily communicate with the motherboard, greatly simplifying things.

_________________________

#Setting up Node
 