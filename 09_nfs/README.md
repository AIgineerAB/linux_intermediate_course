# Network File System - NFS

<a href="https://youtu.be/Rkddzogpiak" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/linux/nfs.png?raw=true" alt="nfs" width="600">
</a>



## Clone your VM 

For this lecture, you will need to have two Linux machines, so we'll simply clone your VM in virtualbox. Go into a terminal in your host machine and run 

```bash
VBoxManage list vms
```

If VBoxManage doesn't exist you'll need to add a path to it. In windows do this

1. windows -> environment variables
2. under user variables -> path -> edit -> new 
3. add C:\Program Files\Oracle\VirtualBox
4. click ok and reopen a terminal

Shutdown your VM and then run this to clone it

```bash
VBoxManage clonevm "<your_vm_name>" --name "oracle_linux_nfs_server" --register
```

## Setup ssh to your nfs server

Login to your cloned VM in virtualbox and run `ip a` to get the ip address. Now use your host machine to ssh into it

```bash
ssh username@<ip_address>
```

If password authentication is disabled - then enable it 
```bash
sudo vim /etc/ssh/sshd_config
```

Also send in your ssh public key 

```bash
ssh-copy-id youruser@<vm_ip>
```

In your host machine - permanently add this server to your ssh known hosts. 

```bash
vim ~/.ssh/config
```

```text
Host nfs_server
    HostName <server_ip>
    User <server_user>
    Port 22
```

## Constrain the resources of NFS server

As the VM will only act as an NFS server it can be configured to be really weak

```bash
# give it minimal config
VBoxManage modifyvm "oracle_linux_nfs_server" --memory 1024 --cpus 1 --vram 16

# remove graphics as we'll run it headless
VBoxManage modifyvm "oracle_linux_nfs_server" --graphicscontroller vmsvga --accelerate3d off

# verify 
VBoxManage showvminfo "oracle_linux_nfs_server" | grep -Ei 'memory|cpus|vram'
```

Now start the VM in headless mode, that is no display attached
```bash
VBoxManage startvm "oracle_linux_nfs_server" --type headless
```

Now you can ssh into your nfs server and make the booting into text-only system without GNOME and graphical login to save CPU and RAM.

```bash
sudo systemctl set-default multi-user.target
```

multi-user.target means systemd will bring up everything except graphical part.


## Install 

Install nfs-utils and enable nfs-server 

```bash
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server
```


## Setup NFS

Now create a directory under /srv to share data

```bash
sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share
```

Need to change ownership because it has root by default when created under /srv, and the server won't allow anyone to write to it with the permissions 755. Also when client tries to do sudo to gain root privileges, root squashing will happen and that user becomes nobody user.

Now it's time to configure who is allowed to connect to your NFS server. Go into your clients VM and find its ip address. Then inside of your nfs server  

```bash
sudo vim /etc/exports

# add this to the exports file 
/srv/nfs/share <clients_ip>/24(rw,sync,no_subtree_check)
```

this gives read write to that client, and if you have several clients you can add them with just a space. Also no_subtree_check is the recommended default. Subtree checking means an NFS server checks on each request that the file is inside of the exported directory tree.


Export everything form `/etc/exports` with this command 

```bash
sudo exportfs -ra

# check in verbose mode
sudo exportfs -v
```

Now we need to open the firewall to add this service nfs 
```bash
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload

# check default port 
sudo firewall-cmd --info-service=nfs
```

## Client side

On the client side that is the machine which will mount the servers shared folder to read and write file to it.

Install nfs on the client side and mount it

```bash
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nfs/share
sudo mount -t nfs 192.168.1.83:/srv/nfs/share /mnt/nfs/share
```

Make the mount permanent by adding this to `/etc/fstab`

```bash
<server_ip>:/srv/nfs/share  /mnt/nfs/share  nfs  defaults,_netdev  0  0
```



Now test it out by creating a file from the client and a file from the server. Go into each of them to check if the files are there. Also do ls -l to check permissions you see that only the owner has write permissions, it's bad idea to give 777 permissions. 

## Group sharing

Instead we will share with group

Inside both client and server

```bash
sudo groupadd -g 2000 nfsusers
sudo usermod -aG nfsusers <your-user>
```


Inside of the server

```bash
sudo chgrp -R nfsusers /srv/nfs/share
sudo chmod -R 775 /srv/nfs/share    
sudo chmod g+s share
```
