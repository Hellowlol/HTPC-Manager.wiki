This install was tested on DSM 6.1

1. Log into your Synology NAS as administrator 

2. Create a user account `htpcmanager` with any password. This is needed by the SynoCommunity package you will install.  
   Give the user Administrator rights or HTPC-Manager will not run.

3. Go to **Main Menu → Package Center → Settings** and set **Trust Level** to _Synology Inc. and trusted publishers_.

3. In the **Package Sources** tab, click **Add**, type `SynoCommunity` as **Name** and `http://packages.synocommunity.com/` as **Location** and then press **OK** to validate.

4. Go back to the **Package Center** and chose the **Community** tab on the left panel. Find **HTPC-Manager** and click **Install** to start the install.

5. On the **Choose Your Source** screen, type `https://github.com/Hellowlol/HTPC-Manager.git` for **Source URL** and `master2` for **Source branch** and then press **Next**. Press **Apply** to finish install.

6. Go back to the **Package Center** and chose the **Installed** tab on the left panel. Find **HTPC-Manager** and click to view it. Here, the **Status** will say _Running_ and at the bottom there will be a **URL** heading with a link right below it ending with _8087_ (i.e. _http://XXXXXX:8087_) 

7. Launch **HTPC-Manager** by clicking this link. 