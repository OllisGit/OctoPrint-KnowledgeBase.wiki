#OctoPi
Link: https://github.com/guysoft/OctoPi/

# Start & Stop
## HAProxy
```
sudo /etc/init.d/haproxy restart
```
Config location:
```
/etc/haproxy/haproxy.cfg
`````
## OctoPrint Server
Some start/stop commands
```
~/oprint/bin/octoprint server

sudo service octoprint restart

sudo service octoprint stop

~/oprint/bin/octoprint server --debug
```
### Start script
```
sudo service octoprint stop

cd /etc/systemd/system/
sudo nano octoprint.service

sudo systemctl daemon-reload
sudo service octoprint start
```

#Upload folder
```
cd /home/pi/.octoprint/uploads
```


# Python location
```
cd /home/pi/oprint/bin

./pip list
```


# Status
```
netstat -tulpen
ps -ef | grep haproxy
-> at minimum three lines result

ps -ef | grep octoprint
```

# Camera config
Overall documentation:
https://www.raspberrypi.com/documentation/computers/os.html#vcgencmd
PiCam
```
> vcgencmd get_camera
supported=1 detected=1
```
USB-Cam
```
ls  /dev/v4l/by-id/
```

# Setup RaspiCam and USB-Cam (endoscop)
(based on https://community.octoprint.org/t/setting-up-multiple-webcams-in-octopi-the-right-way/32669)

Following steps needed:
- Connect RaspiCam and USB Cam to raspi
- Start Raspi
- At least one Cam should be visible in OctoPrint
- Edit ```sudo /boot/octopi.txt``` switch from ```auto``` to ```raspi``` (leave other lines untouched, optimization could be done later)--> reboot
- In OctoPrint the **RaspiCam** should be visible
- Edit ```sudo /boot/octopi.txt``` switch from ```raspi``` to ```usb``` (leave other lines untouched, optimization could be done later)--> reboot
- In OctoPrint the **USB-Cam** should be visible

Now that we know that both cams could work in OctoPrint let's start configuring both cams

OctoPi supports an infinite number of octopi.txt-style configuration files. They can be placed in ```/boot/octopi.conf.d/```.

Create the second one from the terminal:
```
cd /boot
sudo mkdir octopi.conf.d
sudo cp octopi.txt octopi.conf.d/webcam2.txt
```
Now you should have two identical files, one at ```/boot/octopi.txt``` and one at
```/boot/octopi.conf.d/webcam2.txt```.

- In the first file set ```raspi``` 
- In the second webcam2.txt change to ```usb``` and ```camera_http_options="-n -p 8081"``` this is the second port (first use 8080)

Testing / Restart

You can do a simple curl-call to identify if the camera (mjpg-streamer) is working 
```
curl http://127.0.0.1:8080
<html>
<head><title>mjpg_streamer test page</title></head>
<body>
<h1>Snapshot</h1>
<p>Refresh the page to refresh the snapshot</p>
<img src="./?action=snapshot" alt="Snapshot">
<h1>Stream</h1>
<img src="./?action=stream" alt="Stream">
</body>
</html>
```
If you do that with ```curl http://127.0.0.1:8081``` you will receive ```Failed to connect```, because you didn't restart the new configuration.

Restart of the web cam
```
sudo service webcamd restart
```
Now test with curl for 8081 again and you should the the same HTML-page.

MultiCam - Plugin

In the second line enter:
```
USB 1 http://192.168.178.37:8081/?action=stream
```
