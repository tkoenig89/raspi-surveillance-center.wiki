### Setup image creation
1. Copy [repeatImg.sh](https://github.com/maggifix/raspi-surveillance-center/blob/master/shell_scripts/repeatImg.sh) and [shootImg.sh](https://github.com/maggifix/raspi-surveillance-center/blob/master/shell_scripts/shootImage.sh) to your raspberry
2. Make both executable: **chmod +x**
3. Setup **repeatImg.sh** to start on boot
by adding a line to **/etc/rc.local** ([reference](http://raspberrywebserver.com/serveradmin/run-a-script-on-start-up.html))

### Setup automatic image deletion
1. Copy [cleanupImages.sh](https://github.com/maggifix/raspi-surveillance-center/blob/master/shell_scripts/cleanupImages.sh) to raspberry
2. Make it executable with **chmod +x**
3. Change the amount of minutes to match your removal interval
4. Add the file to **crontab**, to remove images on a regular basis