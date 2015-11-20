### 1. Make sure there is enough power for the umts modem
[max-usb-current](http://raspberrypi.stackexchange.com/questions/27708/is-setting-max-usb-current-1-to-give-more-power-to-usb-devices-a-bad-idea)

### 2. Make sure the usb modem is in the correct mode
Install [usb-modeswitch](http://www.draisberghof.de/usb_modeswitch/)

Create a configuration for your modem (I used the [ZTE F190](https://bbs.archlinux.org/viewtopic.php?id=114567))

### 3. Use umtskeeper to handle crashes of the connection
[umtskeeper website](http://mintakaconciencia.net/squares/umtskeeper/)

Example:

`/.../umtskeeper --sakisoperators "USBINTERFACE='0' OTHER='USBMODEM' USBMODEM='<yourModemID>' SIM_PIN='<yourSIMpin>' APN='CUSTOM_APN' CUSTOM_APN='<yourAPN>' APN_USER='0' APN_PASS='0'" --sakisswitches "--sudo --console" --devicename 'Huawei' --log --silent --monthstart 8 --nat 'no' &>> <fileForLogging> &`

### 4. Make sure to setup everything at system boot
change content of **/etc/rc.local** to something like this

> `#starts modeswitch, starts umtskeeper and will start the camera client`

> `/.../raspi-surveillance-center/shell_scripts/switchUSBmode.sh`

> `\#start shooting images`

> `/.../raspi-surveillance-center/shell_scripts/repeatImg.sh > /dev/null &`