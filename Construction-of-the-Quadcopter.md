###Step 0: Planning
In creating this quadcopter, there are a few steps and skills that should be addressed. The first of these steps is to plan the layout of the quadcopter. It is very important that all of the pieces for the quadcopter not only fit on the frame, but that they are also compatible with each other. Planning before constructing the quadcopter will save a lot of time in the long run. 

It is also necessary to address some skills that will make the quadcopter process easier. However, while these skills are useful in creating a quadcopter, they are by no means prerequisites, and if the creative drive and patience is present, it is possible to complete this project without a hefty amount of experience.
  1. Soldering
        Soldering is a very important skill to have when creating a quadcopter. Almost every component in the quadcopter needs to be soldered to another part. That being said, there are two recommendations we have in regards to soldering: 1) If you have never soldered before, practice on a few cheap and simple projects before attempting a quadcopter, and 2) It is very much recommended to purchase a high quality soldering iron, as soldering with a cheap unreliable iron can make the quadcopter process long and arduous. 

  2. Programming Experience
        In order to create the webcam, Python and C are heavily used (though mostly Python). That being said, if programming experience is not present, we recommend practicing with some [simple programs](http://codingbat.com/python) to at least gain some experience with programming. It is also recommended to gain some experience using the Raspberry Pi 2 terminal, as many libraries will be downloaded onto the Pi.

  3. Aviation Experience
        For all of the above skills, experience was recommended, but necessarily mandatory. However, experience with flying quadcopters is almost a prerequisite to constructing a quadcopter. At the very least, it is recommended to purchase either a small toy quadcopter, or a flight simulator to practice with out risking your quadcopter. It is also recommended to take great consideration in the design of your quadcopter, specifically in terms of protection, as the quadcopter will at some point crash (multiple times).

###Step 1: Connecting the ESCs and Motors
The first step of creating a quadcopter is to connect the ESCs and the Motors. An ESC has three outputs, VCC, GND, and Information Signal. Each of these outputs is conveyed to the motor on one of three wires Red(VCC), Black (GND), or Yellow(Information Signal). **Note: It is important to check the schematics for both the ESCs and the Motors. In particular, depending on the brand of ESC, the colors may be different than the ones we used.** The ESC is used to power the motor, using the VCC and GND signals, and to send the instructions from the flight controller to the motor, using the Information Signal. It is very important to make sure that the correct signal from the ESC is going into the correct wire on the motor. 

###Step 2: Connecting the Motors to the Frame
Once the motors and ESCs have been connected, it is time to install the motors into the frame. Beware that depending on which motors and frame was purchased, the holes on the frame may not be separated by a large enough distance for the motor. In this case, the holes can be drilled into the frame. This is also the time to decide on which motor design you wish to go with, as the direction of each individual motor does matter. After the motors are installed, do not install the propellers. 

###Step 3: Setting up the Power Distribution Board

The Power Distribution Board is one of the most important components of the quadcopter. Traces drawn on the board connect each of the wholes marked either + or -. This allows for an easy connection to be made, as in the end the battery can be connected to one port, and each ESC can be connected to its own port. In order to connect the ESC to the PDB, solder the Red and Black input cables into a set of positive and negative ports respectively. This should be repeated for each of the ESCs. Another set of wires should be soldered to a set of ports. This will be used to connect the battery to the PDB. **Note: Do not solder the battery itself to the Power Distribution Board.** It is also possible to construct a power distribution cable, by taking 10 gauge cable and connecting each of the positive ends together, and each of the negative ends together. However, if possible, it is recommended to purchase a Power Distribution Board.

###Step 4: Setting up the Flight Controller

This step is very important towards your quadcopter. The easiest way to program your quadcopter is to flash firmware onto it. The firmware that we used was from [KKMulticopter Flashtool](http://lazyzero.de/en/modellbau/kkmulticopterflashtool). For our quadcopter, we were able to directly connect our flight controller to our computer with the AVR Programmer. The flashtool was then able to place the firmware we selected on. The type of firmware you will want will be based on the design of quadcopter you want. For our quadcopter, we decided to design an X copter, so we used the firmware that would allow for that.

###Step 5: Setting up the Transmitter and Receiver

Depending on which set of Transmitter and Receiver you are using, this process will be fairly easy. If you are using the kit that was used in this project, then the Transmitter and Receiver act on a specific signal that will allow for them to easily bind together. If you purchased a Transmitter and Receiver separately, this step will be dependent on the compatibility of the technologies. The most important feature is the module inside of the transmitter, which is what determines what kind of signal is sent to the receiver. If the two signals (the output signal and the expected input signal) are not the same signal, then it will be impossible to bind the transmitter and receiver. However, if the two are running on the same signal type, then the binding process will be fairly straight forward. **Note: The binding process is dependent on the type of controller you purchase.**

###Step 6: Working the Pi

For this part of the project, it is important to take your time, as coding mistakes are very easy to make, and are not always easy to find. Follow the instructions for downloading [opencv](http://www.pyimagesearch.com/2015/10/26/how-to-install-opencv-3-on-raspbian-jessie/), as well as how to download python. These two pieces of software will be imperative in creating the facial recognition code. Installing pip (a python package manager) is a must as well. This can be obtained by running the command 'sudo apt-get install pip' from the Pi's terminal. Other important libraries include imutils and numpy, both of which can be installed through the 'pip install imutil's or 'pip install numpy' commands. By looking through this guide, and the guides in our references, you should be able design the software to detect and capture images of faces while flying. 

###Step 7: Testing the configuration

At this point, the quadcopter should be ready for some testing. The first thing to do is to connect all of the ESC pins into the Flight Controller, and all of the Flight Controller pins into the Receiver. The exact location of these pins should be labeled on the datasheets. Once all of these pins have been connected, it is time to connect the battery to the power distribution board. Turn on the quadcopter, and turn on/arm the flight controller and push up on the throttle. At this point, you should see all four motors moving. If they are not, this means that somewhere in your path there is a loss of signal. It is very important to address these broken paths as soon as possible, as the quadcopter will be unable to fly with them. Assuming each motor is moving well, and each has been calibrated (to the specifications listed on their datasheets), your quadcopter should be almost ready to fly.


**Motor Setup:**

<a href="http://www.youtube.com/watch?feature=player_embedded&v=pGFYh5CtqpY
" target="_blank"><img src="http://img.youtube.com/vi/pGFYh5CtqpY/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="500" height="400" border="10" /></a>


**Motor Test:**

<a href="http://www.youtube.com/watch?feature=player_embedded&v=6p9yHjdj1l0
" target="_blank"><img src="http://img.youtube.com/vi/6p9yHjdj1l0/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="500" height="400" border="10" /></a>


###Step 8: Balancing

This step will be one of the most difficult, as the quadcopter is naturally in an unbalanced position. In order to balance this system, follow the instructions for the specific motors and flight controller. General tips for this step include 1) Take it slow, as the quad copter can be easily damaged at this stage, 2) Fully understand your system, as even a slight turn in the wrong direction can break a propeller, and 3) Make sure do fly in an isolated space, as damage to both the quadcopter and to other objects can occur during this phase.