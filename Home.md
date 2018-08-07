# Running on a Headless Pi Zero

I recommend using Raspian Stretch Lite for running the device headlessly, and interacting with it via SSH on another device. In order to prevent the process from exiting when one closes the SSH connection, the _nohup_ command is good (I've heard the [Screen](https://raspi.tv/2012/using-screen-with-raspberry-pi-to-avoid-leaving-ssh-sessions-open) program works, too, but have yet to test it). 

To use _nohup_, all you need to do is run the program as follows:

`nohup python Juggernaut.py &`
