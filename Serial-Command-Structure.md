Serial commands are used to create the Raspberry Pi <==> Arduino communication.
They are build like so:
* **3 Letters** make the command name. They are all upper case. Example: "LMS" - set Left Motor Speed. A number from -255 to 255. For more information, see the All Commands section.
* **A Space**. An ASCII white space character.
* **4 Characters** value to be sent with the command.

## All Commands
* Command Name = Sent Parameter = Returns Value?
* ANV (send Analog Value) = A number from 0 to 5 = Yes. A 10-bit Integer (0 to 1024).
* LMS (Left Motor Speed) = A number from -255 to 255. _-255 to 0 is reverse mode on the motor and 0 to 255 is forward mode. 0 is a complete stop._
* RMS (Right Motor Speed) = Completely the same as LMS.
* GDM (Get Distance Measurement) = _Used for an _HC-SR04_ ulstrasonic distance sensor_. Returns the distance in Centigrade (centimetres, CM)