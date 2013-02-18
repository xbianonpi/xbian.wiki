**Q:  What are the SSH credentials?**                 
_A: User:xbian Password:raspberry_

**Q:  Why can't I login into SSH with root?**                 
_A: We disabled the root login by default for security reasons however you can enable root login again in the xbian-config_

**Q:  How can I access xbian-config?**                 
_A: To access xbian-config simply SSH into your pi, xbian-config will automatically pop up_

**Q:  I have an Android device and I want to use it as a remote for XBMC, what app should I use?**                 
_A: The official Android remote is currently broken, use [YATSE XBMC Remote](https://play.google.com/store/apps/details?id=org.leetzone.android.yatsewidgetfree&referrer=utm_source%3Dappbrain%26utm_medium%3Dappbrain_web%26utm_campaign%3Dappbrain_web) instead._

**Q:  I have an iOS device and I want to use it as a remote for XBMC, what app should I use?**                  
_A: There are several options, [XBMC Constellation](https://itunes.apple.com/nl/app/xbmc-constellation/id437807301?mt=8) (Recommended!) and the [Official XBMC Remote](https://itunes.apple.com/nl/app/official-xbmc-remote/id520480364?mt=8)._

**Q:  My Logitech K400 isn't working?**<br />
_A: Make sure you have to evdev module loaded:_
```
sudo modprobe evdev
```
_and this, to make the loading of evdev permanent_
```
echo "evdev" >> /etc/modules
```

**Q:  Is it normal that xbmc uses 99% CPU?**<br />
_A: XBMC doesn't use that much cpu, just that specific page does. To check the correct usage use:_
```
top -n 1 | grep xbmc | awk '{print $10}'
```
_The wrong usage reporting is due to a XBMC bug_