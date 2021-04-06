We have set up the board as per:
[https://github.com/Stu-emhTrade/sailmate/wiki/Setup-CAN-board](https://github.com/Stu-emhTrade/sailmate/wiki/Setup-CAN-board)

We have set up the pi os and wifi as per:
[https://github.com/Stu-emhTrade/sailmate/wiki/Setup-OS-image](https://github.com/Stu-emhTrade/sailmate/wiki/Setup-OS-image)
[https://github.com/Stu-emhTrade/sailmate/wiki/Set-up-wireless-access-point](https://github.com/Stu-emhTrade/sailmate/wiki/Set-up-wireless-access-point)

Get python (3.7) on the Pi
[https://installvirtual.com/install-python-3-7-on-raspberry-pi/](https://installvirtual.com/install-python-3-7-on-raspberry-pi/)

Set up venv.

We'll set up pycharm as an IDE to work with/on the pi via ssh (theres a gotcha in that you can't configure a remote venv in pycharm):
[https://www.hackster.io/Jolley71717/connect-jetbrains-pycharm-to-raspberry-pi-72be15](https://www.hackster.io/Jolley71717/connect-jetbrains-pycharm-to-raspberry-pi-72be15)
[https://intellij-support.jetbrains.com/hc/en-us/community/posts/115000120270-Using-a-virtual-environment-on-a-remote-machine](https://intellij-support.jetbrains.com/hc/en-us/community/posts/115000120270-Using-a-virtual-environment-on-a-remote-machine)

Set up the python app to run on startup

The workflow for the app will be:

On R Pi startup:
Create a file (based on date and incrementer, or just an incrementer)

Set up a can listener on the pi.

For each message that comes down the pipe, write an output message:
Something along the lines of timestamp(S),timestamp(usec),pgn,data.



