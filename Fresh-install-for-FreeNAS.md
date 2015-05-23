This Wiki is for those of us that prefer to bypass FreeNAS plugins for whatever reason and install HTPC Manager in a FreeNAS jail. There are no real advantages or disadvantages over this install versus "replacing" the plugin available under FreeNAS 9.3

1. Log into your FreeNAS via Web GUI and create a jail (please refer to FreeNAS documentation for instructions if unsure)
2. SSH into your FreeNAS and run the `jls` command to see the list of jails on your system
3. Run `jexec [JID] csh` to enter the jail
4. Run the following commands:

    `pkg update & pkg upgrade`

    `pkg install python`

    `pkg install git (should already be installed)`

    `pkg install wget`

    `pkg install nano` (optional, but recommended if you need to edit files)

    `pkg install py27-sqlite3-2.7.9_6`

    `cd /media`

    `wget --no-check-certificate https://bootstrap.pypa.io/get-pip.py`

    `python get-pip.py`

    `pip install psutil`

    `pip install pyopenssl`

    `pip install pillow`

    `git clone https://github.com/Hellowlol/HTPC-Manager.git`

    `cd HTPC-Manager/`

    `python Htpc.py --daemon` (this ensures HTPC Manager runs in the background)

If you followed the steps above and entered the commands as shown above, you should have a working instance of HTPC Manager on your FreeNAS. Enjoy!

Please note that the init scripts provided in the code are not compatible with FreeNAS/FreeBSD. This means that, until a script is included in the code, the `python Htpc.py --daemon` command will need to be ran anytime you reboot.