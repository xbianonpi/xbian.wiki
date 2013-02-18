1) Download the latest XBian version and place the .img file of the downloaded archive in your home folder. Rename the .img to "xbian.img"

2) Open Terminal (ubuntu shortcut default is ctrl+alt+t)

3) Don't have your SD card inserted yet. Type "df -h" and press enter. Now a list will show up with all the disks. 

4) Type "df -h" and press enter again, with the SD card isnterted this time, you should see something else listed, like "sdb1, sdb2 sd3" if it is partitioned or "sdb1" if it isn't. Don't worry if it is called something else, this is common. Make sure to write down the SD card number, or remember it. Don't include the end bit like "1" or "2". It might be something like "sdb"

4b) You may need to use this command: umount /dev/YOUR_DISK

5) Now do 
	
	sudo dd if=xbian.img of=/dev/YOUR_DISK

note: you may be asked for your password. This is because dd is a dangerous command. If you mistype, your computer may get wiped. I am not responsible if this happens, but if you want to ask any questions about installing windows/mac/linux again, feel free to email j.fallon1997@gmail.com  (remember that my windows experience is limited, and I would discourage installing it if your hdd/sdd is wiped :P)

6) Wait, if you have a nice shiny new computer, your good. If not, go get a coffee or something ;P

7) Something like:

	1400832+0 records in
	1400832+0 records out
	717225984 bytes (717 MB) copied, 48.2808 s, 14.9 MB/s


now do: sync
(this ensures that you can take out your SD card safely)
should appear after a few minutes. Congrats, your done! Now just insert your SD card into your pi then power up XD

0) If something goes wrong/is incorrect in this short guide, please contact me on j.fallon1997@gmail.com or the xbian team