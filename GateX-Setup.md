Use a grey-white SD card with atleast 32G capacity.

Before flashing configure Raspberry PI Imager for username, password, hostname, wifi, timezone and locale
Flash latest Raspberry PI OS LITE (64-BIT) on SD Card

Boot SD card in GateX and login to terminal

```
$ sudo apt update
$ sudo apt upgrade
$ sudo apt dist-upgrade
$ sudo raspi-config
```


Enable SSH on raspi-config and then

```
$ sudo reboot
```

After reboot Setup ui dependencies login using your own laptop

```
$ ssh user@hostname.local
$ sudo apt install --no-install-recommends -y xserver-xorg xinit raspberrypi-ui-mods lxsession xterm dbus-x11
$ sudo reboot
```

After reboot check UI works by logging in again and running
```
$ ssh user@hostname.local
$ sudo startx
```

This will show a white topbar and grey desktop only. Right now you can check for touch calibration and screen. 
You can now exit by doing `Ctrl+c`


Now increase the swap to 2G

```
$ sudo nano /etc/dphys-swapfile
```


Find the line that starts with CONF_SWAPSIZE. It will probably be set to 100 (MB) by default. Change this to 2048 to set the swap size to 2GB.
```
CONF_SWAPSIZE=2048
```


To apply the changes, restart the swap service.
```
$ sudo systemctl restart dphys-swapfile
```


Now setup application. `==== MAKE SURE YOUR .env FILE IS CORRECT BEFORE RUNNING ./build.sh ====`
```
$ sudo apt install -y git-core npm
$ sudo npm install -g ts-node env-cmd
$ git clone <repo>
$ cd <repo-folder>
$ ./build.sh
```


after build install the application by running 
```
$ sudo dpkg -i dist/FuelBuddy\ Wheels-0.0.1-alpha-arm64.deb
```

now you have to setup environment variables
```
$ sudo nano /etc/xdg/openbox/environment
```


next setup logrotate
```
$ sudo nano /etc/logrotate.d/fbwheels
```


add this as content

```
/var/log/fuelbuddy-wheels/*.log
{
    daily
    maxsize 50M
    missingok
    rotate 30
    compress
    notifempty
}
```

now setup startup script 
```
$ sudo nano /etc/xdg/openbox/autostart
```


add the following in the last
```
xset -dpms && xset s off
logrotate -f /etc/logrotate.d/fbwheels
(sleep 2s && env-cmd -f /etc/xdg/openbox/environment /opt/FuelBuddy\ Wheels/fuelbuddy-wheels --no-sandbox >> /var/log/fuelbuddy-wheels/wheels.log 2>&1) &
```

Now you can test it out using command on remote ssh

```
$ sudo startx openbox-session --
```

to make it permanent
```
$ sudo cp /etc/X11/xinit/xinitrc /root/.xinitrc
```

replace `. /etc/X11/Xsession` with following in /root/.xinitrc
```
exec openbox-session
```

then to make it boot desktop always.
```bash
sudo nano /etc/rc.local
```
and add this line before the exit command

```bash
startx &