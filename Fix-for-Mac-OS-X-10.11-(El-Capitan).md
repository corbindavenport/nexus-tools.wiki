Starting with Mac OS X 10.11, Apple introduced a new feature called ['System Integrity Protection'](https://en.wikipedia.org/wiki/System_Integrity_Protection) which prevents malicious software from damaging your system. SIP is turned on by default, and keeps applications (including Nexus Tools) from writing to system folders. Nexus Tools works by copying the latest ADB and Fastboot binaries directly to your /usr/bin folder, which SIP blocks access to.

To fix this, you have to turn off Rootless protection on your Mac. There's a few different ways to do it:

* [RootlessToggler](http://1i0ny.de/apps/rootlesstoggler/) is an app that can switch rootless on or off. _This seems to be broken after El Capitan Beta 5._
* Start your Mac holding down Command-R until you see the Apple logo and you'll boot into Recovery. Then click Utilities in the menu bar, and Security Configuration. Then disable 'Enforce system integrity protection'.
* Boot into recovery by pressing the power button and holding down Command-R until you see the Apple logo and you'll boot into Recovery. Open a Terminal from inside the Utilities menu, run the command `csrutil disable` and press enter, and reboot your Mac.

I will work on making Nexus Tools work better on OS X El Capitan once I have access to a Mac running it, but for now this works fairly well.



### Other options

If you would rather not disable System Integrity Protection, you can manually modify the Nexus Tools script to install to a different folder. Once you download the script, change the bash variables `ADB` and `FASTBOOT` to something else.

For example, this:

```
ADB="/usr/bin/adb"
FASTBOOT="/usr/bin/fastboot"
```

Can turn to this:

```
ADB="/Users/Corbin/Documents/"
FASTBOOT="/Users/Corbin/Documents"
```

Then make sure the script is marked as executable (run `chmod +x install.sh`) and add it to your $PATH [like this](http://architectryan.com/2012/10/02/add-to-the-path-on-mac-os-x-mountain-lion/#.Vg3tX0rkJvo).