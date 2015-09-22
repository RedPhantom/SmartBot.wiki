You need to identify the name of the serial port your Arduino is connected to. On the Raspberry Pi, perform the command `ls /dev/tty*` which will show all of the terminals on the Pi. You should see something that looks like `ttyACM0`. If the number is not a 0, than change it to whatever appears on your Pi.

Next, to start the SBcontrolPi.py script that control the robot, we want to move to the folder of the installation in a terminal. I saved my script at `/home/pi/Documents/SBcontrolPi.py`. 
I will navigate to there with the command `cd /home/pi/Documents/` (cd = change directory).

Then I will start the script like this: `sudo python SBcontrolPi.py ttyACM0`. Let's explain:
* sudo - Give the script root permissions to talk through Tcp.
* python - The name of the interpreter of the code.
* SBcontrolPi.py - The name of the script we run.
* ttyACM0 - The argument of the Serial port. Change it to the name of the port on your side.

**Note: Paths, directories and file names are Case SENSITIVE. The serial port name too.**

