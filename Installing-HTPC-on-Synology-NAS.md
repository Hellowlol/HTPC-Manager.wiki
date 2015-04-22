### Please note there are issues with this install, which are noted below

Log into your Synology NAS
* Open Package Center and click "Settings"
* Select "Package Sources" and click "Add"
* Enter [synocommunity] for **Name** and [http://packages.synocommunity.com] for **Location**
* Accept the Certificate when prompted
* Click OK to return to Package Center
* On the sidebar, choose "Community", look for "Git", and click **Install**
* While still viewing "Community" applications look for "Python" and click **Install**

SSH into your Synology NAS (From a Windows machine, use Putty; from a *nix/Mac use Terminal)
* Run the following commands:

`alias git="/volume1/@appstore/git/bin/git"`

`cd /volume1/@appstore`

`git clone https://github.com/Hellowlol/HTPC-Manager.git`

`cd HTPC-Manager`

`python Htpc.py --daemon`

You should be able to point your browser to http://NAS:8085 (where NAS is either the hostname or IP address of your Synology NAS).

Issues observed:

1. Unable to update through GUI even if you change ownership of HTPC-Manager directory to a non-root user
2. Restarting HTPC Manager through Web GUI crashes and can only be recovered by SSH'ing into NAS and rerun `python Htpc.py --daemon`