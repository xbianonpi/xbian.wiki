Introduction to multiple sources

# Why multiple sources?
Because it's extremely handy!
A raspberry is very slow in scanning media, we all know that.
And i have about 2TB of movies (mix of sd,720p and 1080p), and about 1TB of music.
Image how long that would take.

# Why not exporting the library?
I download too much movies to keep exporting my library.
So syncing to mysql is an better, and much faster way.
# Notes
You need an mysql server with the user xbmc and password xbmc.
Ofcourse you can change that if you like.

ALSO KEEP THE XBMC VERSIONS IN SYNC. THAT MEANS XBIAN 1.0 ALPHA 3 (BETA 2) MEANS THAT YOU HAVE TO INSTALL XBMC 12.0 BETA 2. AND KEEP THIS IN SYNC, OTHERWISE YOU HAVE AN MESSED UP LIBRARY!

In advancedsettings.xml
```
<advancedsettings>
	<videodatabase>
        <type>mysql</type>
        <host>192.168.1.x</host>
        <port>3306</port>
        <user>xbmc</user>
        <pass>xbmc</pass>
    </videodatabase> 
    <musicdatabase>
        <type>mysql</type>
        <host>192.168.1.x</host>
        <port>3306</port>
        <user>xbmc</user>
        <pass>xbmc</pass>
    </musicdatabase>
<pathsubstitution>
<substitute>
    <from>special://profile/sources.xml</from>
    <to>SMB://192.168.1.x/xbmc/sources.xml</to>
  </substitute>
  <substitute>
    <from>special://profile/mediasources.xml</from>
    <to>SMB://192.168.1.x/xbmc/mediasources.xml</to>
  </substitute>
</pathsubstitution>
</advancedsettings>
```
Edit the <to> value's to your need.

# It's not working
Look in your xbmc.log probably there is an error.