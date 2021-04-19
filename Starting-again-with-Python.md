### We have set up the board as per:


[https://github.com/Stu-emhTrade/sailmate/wiki/Setup-CAN-board](https://github.com/Stu-emhTrade/sailmate/wiki/Setup-CAN-board)

### We have set up the pi os and wifi as per:


[https://github.com/Stu-emhTrade/sailmate/wiki/Setup-OS-image](https://github.com/Stu-emhTrade/sailmate/wiki/Setup-OS-image)
[https://github.com/Stu-emhTrade/sailmate/wiki/Set-up-wireless-access-point](https://github.com/Stu-emhTrade/sailmate/wiki/Set-up-wireless-access-point)

### Set up venv.

[https://www.techcoil.com/blog/how-to-use-python-3-virtual-environments-to-run-python-3-applications-on-your-raspberry-pi/](https://www.techcoil.com/blog/how-to-use-python-3-virtual-environments-to-run-python-3-applications-on-your-raspberry-pi/)

### We'll set up pycharm as an IDE to work with/on the pi via ssh (theres a gotcha in that you can't configure a remote venv in pycharm):

[https://www.hackster.io/Jolley71717/connect-jetbrains-pycharm-to-raspberry-pi-72be15](https://www.hackster.io/Jolley71717/connect-jetbrains-pycharm-to-raspberry-pi-72be15)

[https://intellij-support.jetbrains.com/hc/en-us/community/posts/115000120270-Using-a-virtual-environment-on-a-remote-machine](https://intellij-support.jetbrains.com/hc/en-us/community/posts/115000120270-Using-a-virtual-environment-on-a-remote-machine)

### Gonna need a CAN reader:

[https://python-can.readthedocs.io/en/master/](https://python-can.readthedocs.io/en/master/)


Have built a simple app `main.py` to read the messages and write to a logfile.

### Set up the python app to run on startup

made a shell script called run-on-startup.sh to run main.py on startup

need to make this executable `chmod 755 run-on-startup.sh`

and add it to the bottom of boot process:
`sudo nano /etc/rc.local`
add `bash home/pi/github/sailmate/scripts/run-on-startup.sh` to the end



