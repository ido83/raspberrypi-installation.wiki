To check the current setting:

sudo iw dev wlan0 get power_save

If you are/will be affected, it will reply with:

power_save: on

If so, all you need to do is:

sudo iw dev wlan0 set power_save off
