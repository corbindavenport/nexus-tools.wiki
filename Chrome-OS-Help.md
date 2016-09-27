**Chrome OS is not officially supported by Nexus Tools, but it has been proven to work. Having developer mode enabled is required for this to work.**

If you have [read/write access to your file system first](https://sites.google.com/site/cr48ite/getting-technical/remove-rootfs-verification-make-read-write), or bash execute will not work, in which you must run 'bash install.sh'. Otherwise, './install.sh' will work fine.

````
wget https://raw.githubusercontent.com/corbindavenport/nexus-tools/master/install.sh
sudo chmod +x install.sh
./install.sh
````

Run the following command if ~/.bash_profile is unaltered:

`PATH=~/.nexustools:$PATH echo 'export PATH=$PATH:~/.nexustools' >> ~/.bash_profile`

*Credit to [ProfessorKaos64](https://github.com/ProfessorKaos64) for creating these instructions.*