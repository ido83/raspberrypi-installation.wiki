https://geekworm.com/blogs/news/how-to-mount-usb-storage-on-raspberry-pi

https://www.raspberrypi-spy.co.uk/2014/05/how-to-mount-a-usb-flash-disk-on-the-raspberry-pi/

Prepare the Mount Point
First make a directory in which to mount the USB drive

sudo mkdir /mnt/usbstorage
Make pi the owner of the mounted drive and make its permissions read, write and execute for it

sudo chown -R pi:pi /mnt/usbstorage
sudo chmod -R 775 /mnt/usbstorage
Set all future permissions for the mount point to pi user and group (explanation can be found here)

sudo setfacl -Rdm g:pi:rwx /mnt/usbstorage
sudo setfacl -Rm g:pi:rwx /mnt/usbstorage
Determine the USB Hard Drive Format
You also need to know the file system the drive is formatted with

sudo blkid
You will see something like this. Again it is the sda1 line we are interested in. Note the TYPE="exfat" at the end, you will need this for the fstab file. It is easiest to copy it now and paste it after running nano in the next step.

/dev/mmcblk0p1: SEC_TYPE="msdos" LABEL="boot" UUID="787C-2FD4" TYPE="vfat"
/dev/mmcblk0p2: UUID="3d81d9e2-7d1b-4015-8c2c-29ec0875f762" TYPE="ext4"
/dev/sda1: LABEL="HTPCGuides" UUID="BA8F-FFE8" TYPE="exfat"
Update your repositories if your hard drive is anything but ext4 as the TYPE above

sudo apt-get update
Now mount the usb stick in there. If it is NTFS you will need to install some utilities first

sudo apt-get install ntfs-3g -y
If the drive is exfat install these utilities

sudo apt-get install exfat-utils -y
For all drive types mount the usb with this command, -o insures pi is the owner which should avoid permission issues

sudo mount -o uid=pi,gid=pi /dev/sda1 /mnt/usbstorage
If you get an error use this syntax

sudo mount -t uid=pi,gid=pi /dev/sda1 /mnt/usbstorage
If the mount -t command returns an error then use this syntax

sudo mount uid=pi,gid=pi /dev/sda1 /mnt/usbstorage
If you are getting this drive is already mounted errors then you are probably using a distro which automounts the drives which you can either continue using but then you should remove the /etc/fstab entries. You will have to uninstall the automounting software if you want to mount using the method in this guide.

Remove the automounting software with this command

sudo apt-get remove usbmount --purge