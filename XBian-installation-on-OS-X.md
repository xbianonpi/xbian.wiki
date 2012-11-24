_Note: We are NOT responsible for any data loss so follow this guide carefully_

1. Download the latest XBian version and place the .img file of the downloaded archive on your desktop. Rename the .img to "xbian.img".

1. Open terminal; Spotlight -> Terminal.
![Spotlight -> Terminal ](http://i.imgur.com/ye1vD.png?1)

1. 3. Type "df -h" and press enter. Now a list will show up with all the disks. 
1. ![output](http://i.imgur.com/xMsFk.png)

1. 4. Plug in your SD card into your SD Card reader. Type "df -h" again and press enter. The list will be about the same as the one from the previous step however one entry is added. We need to get the disk number now. In my case this was "3". Remember this disk number, we will refer to this number later in this tutorial as "Y".
1. ![output](http://i.imgur.com/Ex5uO.png)
1. _NOTE: Make 100% sure that you have found the right disk number otherwise this can result in data loss_

1. 5. Now execute the following commands. Replace all the "Y"'s with your disk number that you got from set4(in my case the disk number is "3"). NOTE: You may have to enter your password
1. ```
1. sudo diskutil unmount /dev/diskYs1
1. sudo dd bs=1m if=~/Desktop/xbian.img of=/dev/rdiskY
1. ```
1. ![Installation](http://i.imgur.com/gSSYH.png)
1. Congratulations! XBian is now being installed onto your SD-Card. If you want to see the progress press "ctrl + t". The installation can take a few minutes depending on your hardware.

1. 6. When the installation is done you will see something like the picutre below
1. ![done](http://i.imgur.com/Q2ZSA.png)

1. Now execute "sudo diskutil eject /dev/rdiskY" (replace the "Y" with your disk number from step 4) to safely unmount your SD-Card. 

1. 7. Done! :) Plug-in the SD Card into your Pi and power it on to enjoy XBian! :)



