Nexus Tools 6.0 and later is written as a native application, replacing the older bash script. The updated codebase fixes many bugs and allows more features to be added, but since it's now an executable that isn't signed, macOS usually won't run it by default.

**The `install.sh` command will automatically do this for you, if given superuser permission.** The Nexus Tools application itself does not require running in sudo mode. If you don't want to grant sudo permission, you can fix Nexus Tools manually with these steps:

1. Download the [latest macOS release](https://github.com/corbindavenport/nexus-tools/releases/latest/download/nexustools-macos-x64.zip) from the Releases page, and unzip it.
2. Open the Terminal app on your Mac.
3. Type in `sudo xattr -cr`, then a space, then drag in the Nexus Tools executable, then press Enter on your keyboard.

Nexus Tools should now run on your Mac. Just drag it into the Terminal window and press Enter on your keyboard to run.