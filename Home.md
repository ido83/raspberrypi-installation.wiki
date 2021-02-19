Supplies:
- Raspberry Pi 4 Model B (1/2/4 GB RAM)
- USB power supply
- Ethernet cable
- Personal computer

Steps:
1. Downloading Required Softwares - [download](https://www.raspberrypi.org/software/)
2. Writing OS to SD Card - Raspberry Pi Imager or custom tool like rufus
3. At root folder create "ssh" File without any extensions
4. Power Up Pi (insert the sd card before !!!)
5. On Windows 10 go to Control Panel--> Network and Internet --> Network Connections, right-click on Wi-Fi select properties, go to sharing section and check on “Allow other network users to connect through this computer’s Internet connection”. Make sure that Home network connection is Ethernet. Save and close the window. (disable it after next step)
6. Connect the pi to pc with lan
7. Use SSH Client, enter raspberrypi.local or the IP address as host and leave 22 as default port in the server section.
8. Login with default login info (pi as user name and raspberry as password)
9. sudo raspi-config and edit Wi-Fi settings or edit  manually like this: /etc/wpa_supplicant/wpa_supplicant.conf and set 
`network={
    ssid="testing"
    psk="testingPassword"
}`
[reference](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)
10. Reboot pi, disconnect the lan cable and disable #5
11. passwd to change password
12. Update: sudo apt-get update ; sudo apt-get upgrade
DONE!
connect fan:
https://www.youtube.com/watch?v=jfzOjDSyjuo

pin ground and v5 (#4 and #6)

