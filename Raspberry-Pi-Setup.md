1. Install Raspbian
1. [Install NoIR camera hardware](https://thepihut.com/blogs/raspberry-pi-tutorials/16021420-how-to-install-use-the-raspberry-pi-camera)
1. Enable camera  
    a. Terminal: `sudo raspi-config`  
    b. Interfacing Options > Camera > Enable > Yes  
    c. Update to latest firmware: `sudo rpi-update`
1. Install [Processing](https://github.com/processing/processing/wiki/Raspberry-Pi) and the necessary dependencies:  
    a. [OpenGL video playback for Processing](https://github.com/gohai/processing-glvideo).  
This library allows the NoIR camera to work in Processing on the Raspberry Pi. Also, ensure to add `bcm2835_v4l2` in `/etc/modules` so that the camera kernel is loaded and available.  
    b. [PixelFlow](https://github.com/diwi/PixelFlow)  
There is an issue in using this library on the Raspberry Pi... To be investigated in [issue #33](https://github.com/jansensan/kinetic-cabinet/issues/33).


## TBC

1. Enable [OpenGL](http://www.raspberryconnect.com/gamessoftware/item/314-trying_out_opengl_on_raspberry_pi_3)
1. Install [Java](https://www.raspberrypi.org/blog/oracle-java-on-raspberry-pi/) (required for PixelFlow Processing library).


## Remote Utils

1. Enable [SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/)
1. Install [VNC](https://www.raspberrypi.org/documentation/remote-access/vnc/README.md)