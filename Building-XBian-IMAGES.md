_this workflows and tools delivered by XBian are still under testing/development. structures, commands, requirement may change anytime without prior notice. if inconsistence is found or bug within scripts it has to be reported as for any other XBian component at [git's issue tracker](https://github.com/xbianonpi/xbian/issues). at this very moment not all XBian repositories have been converted to the new structure. as the toolchain matures, we are adding more repositories_

To create XBian Images you don't need to compile anything as they are all already precompiled by us and distributed via public APT repository.

Tool we provide for Images creation will (as part of it's process) download what's needed automatically. Although no other knowledge/skills are needed for this particular process, please take the time and read also [Building XBian packages](https://github.com/xbianonpi/xbian/wiki/Building-XBian-packages).

Only one repository is needed for that task. And that is https://github.com/xbianonpi/xbian. So clone it first:
```
git clone https://github.com/xbianonpi/xbian
```

The Image creation tool depends on few packages, let's install them:
```
apt-get install debootstrap qemu-user-static schroot kpartx parted btrfs-tools dosfstools u-boot-tools
```

then just proceed to the folder where your cloned **xbianonpi/xbian** is located and start the process
```
cd xbian-build-img
./run.me --arch PLATFORM-TO-BUILD-FOR
```

where PLATFORM-TO-BUILD-FOR is currently one of **rpi** and **imx6** .

mk & anaconda
2014