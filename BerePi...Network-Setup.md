## BerePi Network setup

- Check current network status
  1. `ifconfig` shows network information
  1. `ip addr show` gives IP address  
![ifconfig](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/ifconfig.png) 

- Wi-Fi setting
  1. plug in Wi-Fi dongle in to the USB port of RaspberryPi
![dongle](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/wifi_dongle.jpg)
  1. edit /etc/network/interfaces, `sudo vim /etc/network/interfaces`
![vim interfaces](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/interfaces.png)
  1. un-comment (delete # at the front of each line)
    - use one at a time, OPEN mode or WPA mode
    - fill in SSID and KEY
    - close vi editor (:wq)
    - this is example of my Wi-Fi config
![Wi-Fi setting](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/wifi_config.png)     
  1. network restart, type `sudo service networking restart`
    - or just reboot, type `sudo reboot`
![service restart](https://raw.githubusercontent.com/jeonghoonkang/BerePi/master/files/service_networking.png)

## Index

[[Follow next step | BerePi...Network-Setup]]

[[Previous step |Setup-SD-Card-memory...OS-installation ]]

[[to the Home | How-to...BerePi]]