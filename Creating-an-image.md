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
```