Wire the NMEA 2000 network to the board. CAN-hi = White, CAN-lo = blue, ground = black, don't wire in the 12v network power.

Instructions here:
[https://copperhilltech.com/pican2-controller-area-network-can-interface-for-raspberry-pi/](https://copperhilltech.com/pican2-controller-area-network-can-interface-for-raspberry-pi/)

download CAN Utils
`sudo apt-get install can-utils`
open a CAN bus socket
`sudo /sbin/ip link set can0 up type can bitrate 250000`

test that the pi is on the network using
`candump can0`

This should output a stream of network data.
Note: at least one other device needs to be on the network obviously.


Once the drivers are installed, edit the startup script to include setting up the CANbus socket on startup.

`sudo nano /etc/rc.local`

Add `sudo /sbin/ip link set can0 up type can bitrate 250000` to the bottom.


