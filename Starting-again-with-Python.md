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
 -- parking here to get that reader working before worrying about the rest --

Set up the python app to run on startup

The workflow for the app will be:

On R Pi startup:
Create a file (based on date and incrementer, or just an incrementer)

Set up a can listener on the pi.

For each message that comes down the pipe, write an output message:
Something along the lines of timestamp(S),timestamp(usec),pgn,data.



