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

# Status
```
netstat -tulpen
ps -ef | grep haproxy
-> at minimum three lines result

ps -ef | grep octoprint
```