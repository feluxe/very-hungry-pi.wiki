### The Situation

Let's say you have a machine called LAPTOP and you want to share the `home` directory of user PETER with your Pi via NFS (Network File System).

### The Result

In this tutorial you'll use NFS to share PETER's `home` directory with the Pi, so that it will be available on the PI at `/import/LAPTOP/PETER/home/` and we'll use `autofs` to automatically mount the `home` directory on the Pi, whenever LAPTOP is available.

### Step by Step Guide

In this tutorial we assue LAPTOP has the ip `192.168.178.20` and PI has the ip `192.168.178.10`. Just replace them with your own ip's. Of cause replace user PETER with your user as well.

#### Create identical users.

In order to prevent permission errors you should have user PETER available on both the LAPTOP and your PI, with the same uid (user id) and gid (group id).

So first figure out uid and gid of user PETER on the LAPTOP. Run this command on LAPTOP:

    $ id PETER

Let's say uid and group id for user PETER are `1000`.

Create user PETER on PI:

    $ sudo adduser PETER --uid 2000

#### Export `home` dir on LAPTOP

Now we need to setup an NFS server on the laptop to *export* the home directory. Run the following commands on LAPTOP.

Install packages:

    $ sudo apt-get install nfs-kernel-server rpcbind nfs-common

Open `/etc/default/rpcbind` and add/change this line:
	
    OPTIONS=""

Open `/etc/hosts.deny` and add/change these lines:
    
    rpcbind:ALL

Open `/etc/hosts.allow` and add/change these line:

    rpcbind: 192.168.178.20

Open `/etc/default/nfs-kernel-server` and add/change these line:

    NEED_SVCGSSD="NO"

Open `/etc/default/nfs-common` and add/change these line:

    # Do you want to start the idmapd daemon? It is only needed for NFSv4.
    NEED_IDMAPD="YES"
    # Do you want to start the gssd daemon? It is required for Kerberos mounts.
    NEED_GSSD="NO"

Open `/etc/exports` and add:

    /home          192.168.178.10(ro,sync,crossmnt,no_subtree_check,root_squash)
    /home/PETER    192.168.178.10(ro,sync,no_subtree_check,root_squash)

Now run these commands:

    $ sudo service rpcbind restart
    $ sudo service nfs-kernel-server restart


Your `home` dir should now be ready for import on your PI.

#### Import `home` dir on PI:

Now we need to import the exported home directory on the PI. Run the following commands on your PI.

First install `autofs` to automount LAPTOP's exports.

    sudo apt-get install autofs

Create the directory to which we mount the imported `home` directory.
 
	sudo mkdir -p /import/LAPTOP/PETER

Set permissions for the import dir:

	sudo chown PETER:PETER /import/LAPTOP/PETER
	sudo chmod 770 /import/LAPTOP/PETER

Open `/etc/auto.master` and add these lines:

    /import/LAPROP/PETER     /etc/auto.LAPTOP --ghost

Create `/etc/auto.LAPTOP` and add these lines:

    home    -fstype=nfs4,ro,retry=3,rsize=131072,wsize=131072,tcp 192.168.178.20:/home/PETER


Restart the autofs service:

    $ sudo service autofs restart


Reboot both machines, LAPTOP and PI and login with user PETER on both.
You should now have PETER's `home` dir available on PI at `/import/LAPTOP/PETER/`. Now you can use this directory as a backup source for *vhpi*. Yay! :D
