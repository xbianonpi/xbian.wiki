# Preparing the SD card

SSH into your XBian installation and execute the following commands

```# Make sure all packages are up-to-date & clean APT/DPKG to free up space
sudo su # default password = raspberry
stop xbmc
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get autoremove -y
sudo apt-get purge -y $(dpkg --get-selections | grep deinstall | awk '{print $1}')
sudo apt-get clean
sudo dpkg --clear-avail
sudo dpkg --configure -a

# Clean XBMC configuration, don't execute this if you want to keep your XBMC configuration
rm -r /home/xbian/.xbmc/media
rm -r /home/xbian/.xbmc/sounds
rm -r /home/xbian/.xbmc/system
rm -r /home/xbian/.xbmc/temp
rm -r /home/xbian/.xbmc/userdata/LCD.xml
rm -r /home/xbian/.xbmc/userdata/Lircmap.xml
rm -r /home/xbian/.xbmc/userdata/RssFeeds.xml
rm -r /home/xbian/.xbmc/userdata/Thumbnails
rm -r /home/xbian/.xbmc/userdata/addon_data
rm -r /home/xbian/.xbmc/userdata/keymaps
rm -r /home/xbian/.xbmc/userdata/library
rm -r /home/xbian/.xbmc/userdata/playlists
rm -r /home/xbian/.xbmc/userdata/profiles.xml

# Link libraries & handle dependency descriptions for loadable kernel modules  
sudo depmod -a
sudo ldconfig

# Manually check /home/xbian for leftovers (like logs) and remove them 
# Manually check /lib/modules for leftovers (like module maps for unused kernels)
# Manually check /etc/apt/sources.list (for unwanted deb sources)

# Remove lirc backup files, remove unwanted files and clear logs
rm -rf /etc/lirc/*xbian*
sudo rm -rf /home/xbian/.xbmc/userdata/addon_data/plugin.xbianconfig/.firstrun
sudo rm /var/log/*.gz
sudo rm /var/log/*log.*
sudo echo "" > /home/xbian/.bash_history
sudo echo "" > /root/.bash_history
rm /var/swapfile

# Stop the system
sudo halt

# Unplug the power now and put your SD card into your computer, for this guide we used a Ubuntu 13.04 virtual machine

# Create a clean directory & mount point
sudo su
cd ~
rm -rf xbian
mkdir xbian
cd ~/xbian
mkdir part2mount

# Setting up the BTRFS image
dd if=/dev/zero of=part2 bs=1M count=1100
losetup /dev/loop0 part2
mkfs.btrfs -L xbian-root-btrfs /dev/loop0
mount -o compress=lzo /dev/loop0 part2mount/

# Setting up BTRFS directoy structure & snapshots
btrfs sub create part2mount/root
btrfs sub create part2mount/root/@
btrfs sub create part2mount/home
btrfs sub create part2mount/home/@

# NOTE: Adapt "/media/koenkk/xbian-root-btrfs/root/@/" in the following commands to your own values
rsync -av --progress '/media/koenkk/xbian-root-btrfs/root/@/' 'part2mount/root/@' 
rsync -av --progress '/media/koenkk/xbian-root-btrfs/home/@/' 'part2mount/home/@' 
btrfs sub snap part2mount/root/@ part2mount/root/@safe
btrfs sub snap part2mount/home/@ part2mount/home/@safe

# Resizing the BTRFS filesystem, repeat this until an out of space error appears
btrfs filesystem res -100M part2mount 

# Remember the BTRFS partition size, remember this as [sizefromdmesg]
dmesg | tail 

# Creating part2 of the image, replace [sizefromdmesg] with your result of the previous step
umount ./part2mount
losetup -d /dev/loop0
dd if=part2 of=part2image bs=512 count=[sizefromdmesg]/512 

# Creating part1 of the image, in the next step remember the starting block size 
# of the second partition on the SD card as [startingblockfromfdisk]
sudo fdisk -l

# In the next step, change /dev/sdc to your own value
sudo dd if=/dev/sdc of=xbianimage bs=512 count=[startingblockfromfdisk]

# Combine part1 & part2
cat part2image >> xbianimage

# Correct the partition table
fdisk xbianimage
# Now press: d, 2, n, p, 2, enter, enter, w, enter

# Done! :) (xbianimage is the resulting image file)
```