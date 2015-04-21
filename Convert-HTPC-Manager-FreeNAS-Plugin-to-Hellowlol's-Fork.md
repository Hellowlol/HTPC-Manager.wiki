This guide goes over how to switch the FreeNAS HTPC-Manager plugin to Hellowlol's fork. You will be installing the default FreeNAS HTPC-Manager plugin which is the main fork from styxit and changing it to use this fork instead.

You will need ssh access to your FreeNAS box to do this.<br>These notes go over downloading HTPC-Manager into it's own plugin jail. You can also install HTPC-Manager along with other plugins into one plugin jail.

Install the default HTPC-Manager plugin from the FreeNAS web interface
````
Plugins > Available
````

SSH to your FreeNAS box<br>It's up to you to figure this step out

Switch to the htpc-manager plugin jail.<br>Find the jail ID HTPC-Manager is running as
````
jls
````

You will see all your jails
````
   JID  IP Address      Hostname                      Path
     1  -               htpcmanager_1                     /mnt/zpool/jails/htpcmanager_1
````

Execute the jail shell for this jail (make sure you enter the correct JID from the list above in the command below)
````
jexec 1 csh
````

Stop the service
````
service htpc-manager stop
````

Change to the directory the program installed to
````
cd /usr/pbi/htpc-manager-amd64/share/htpc-manager
````

Backup the default install, just in case something breaks
````
tar zcvf HTPC-Manager.tgz HTPC-Manager/
````

Remove the directory
````
rm -rf HTPC-Manager/
````

Git clone Hellowlol's fork
````
git clone https://github.com/Hellowlol/HTPC-Manager.git HTPC-Manager
````

If `git clone` fails, you may need to install it
````
pkg install git
pkg delete -f gettext
pkg upgrade
````

Change the owner to meda
````
chown -R media:media HTPC-Manager
````

Start the service
````
service htpc-manager start
````

HTPC-Manager should now be running on Hellowlol's fork.<br>You may need to reconfigure a few settings.

If all is well, you can remove the backup or keep it somewhere else.
````
rm HTPC-Manager.tgz
````
