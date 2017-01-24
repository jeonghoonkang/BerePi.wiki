## Prepare
  1. Download prepared image file
   - Why use this pre-setting image ?
      - This image includes BerePi source code to run CO2, SHT2x, LCD, LED...
      - Also, required python packages are pre-installed, such as requests, twisted, pip, I2C...
      - Many of shell config files are all set, /etc/rc.local, /etc/networks/interfaces...
   - Download on the Macbook Terminal
    - `wget http://cogcom.asuscomm.com:6080/open/raspi_4G_2016_0112.zip`
    - `wget http://125.7.128.54:8070/wordpress/pub/devel/raspi/raspi_4G_2015_0707.zip`
    - if you loose connection, you can continue download, `wget -c` option
   - `unzip raspi_4G_2015_0707.zip` will give raspi_4G_2015_0707.img
![Download Image](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/download_image.png)
    - unzip message but it is working properly
      <pre>
unzip raspi_4G_2015_0707.zip
Archive:  raspi_4G_2015_0707.zip
warning [raspi_4G_2015_0707.zip]:76 extra bytes at beginning or within zipfile (attempting to process anyway) error [raspi_4G_2015_0707.zip]:  reported length of central directory is -76 bytes too long (Atari STZip zipfile?  J.H.Holm ZIPSPLIT 1.1 zipfile?).  Compensating...
  inflating: raspi_4G_2015_0707.img  
note:  didn't find end-of-central-dir signature at end of central dir.
(please check that you have transferred or created the zipfile in the appropriate BINARY mode and that you have compiled UnZip properly) 
</pre>

  2. Copy download file to SD card
   - Follow **ApplePi Baker** image writer instruction, [ApplePi Image Writer](http://www.tweaking4all.com/hardware/raspberry-pi/macosx-apple-pi-baker/)
     - You need uncheck application security option which approves run permission, Internet download application on the Control Panel
     ![applepi](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/applepi.png)
   - or Shell command-line SD card write, [Mac OSX command-line SD Card ](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)

## Setup cables and power up
  1. Insert SD Card to RaspberryPi 
  1. Connect RaspberryPi with Laptop LAN port
   - Be sure connect LAN cable, before power up RaspberryPi  
![connect raspi](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/connect_raspi_laptop.jpg) 
  1. Power UP
   - Plug Micro USB cable to supply power port of RaspberryPi

## Check network connection
  1. Ping to RaspberryPi from Laptop
![Ping](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/ping_login.jpg) 
   - `ping 169.254.0.2`
   -  169.254.0.2 is pre-defined fixed IP address for Direct LAN connect 
     - if you remove this `odd networking conf.`, after setup all Linux, you can edit /boot/cmdline.txt
     - get rid of words `ip=169.254.0.2`
       - https://pihw.wordpress.com/guides/direct-network-connection/
   - if Ping is not working, try to turn off Wi-Fi connection to Internet, make LAN connection alone without other network

## Log-in to RaspberryPi & init setup
  1. `ssh pi@169.254.0.2`
     - ID : pi
     - Pasword : tinyos  
  1. `sudo raspi-config` will give you graphical tool
   - Expand SD memory size to use maximum capacity
![Expand SD memory](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/expand_sd.png)  
     - Download Image file was generated for 4G SD card memory, without expand this, we will just use 4G Byte disk memory. Thus this expand process should be done every new install SD card.  
   - Change Hostname which you want 
![Advanced stting](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/advanced.png)
![hostname](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/hostname.png)   
   - Reboot `sudo reboot`
   - After rebooting, you may check `df -h` if expand SD has done well
![SD capacity](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/df.png)   

## Index
[[Follow next step | BerePi...Network-Setup]]

[[to the Home | How-to...BerePi]]
