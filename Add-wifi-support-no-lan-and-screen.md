- Put the Raspberry Pi OS SD card into your computer
- Navigate to the boot directory
- Add your wpa_supplicant.conf file

## Raspbian Buster:

`country=US # Your 2-digit country code  </br>
ctrl_interface=DIR=/var/run/wpa_supplicant \   
GROUP=netdev   \
network={   \
    ssid="YOUR_NETWORK_NAME"  \
    psk="YOUR_PASSWORD"   \
    key_mgmt=WPA-PSK  \
}`  \

## If you're using Raspbian Jessie or older, use this instead:

`network={  
    ssid="YOUR_NETWORK_NAME"  
    psk="YOUR_PASSWORD"  
    key_mgmt=WPA-PSK  
}`  


- add empty "ssh" file
- Put your SD card in the Raspberry Pi, boot, and connect
- ssh pi@raspberrypi.local
- passwd to change password
- sudo raspi-config to set configuration
- reboot
- search ip and ssh to it ssh pi@<pi ip>