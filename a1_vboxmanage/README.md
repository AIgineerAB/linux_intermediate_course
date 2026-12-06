# Appendix 1 - VBoxManage

**manage disk size**

<a href="https://youtu.be/f5LOB775kio" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/linux/vbox_disk.png?raw=true" alt="manage disk size with vbox" width="600">
</a>

In this lecture, we'll dive into the command tool VBoxManage to control our VMs inside of VirtualBox. The GUI is quite limited and varies from different operating systems. With the command line tool VBoxManage you get much more flexibility.

## Setup path

Start with

```bash
VBoxManage list vms
```

If VBoxManage doesn't exist you'll need to add a path to it.

**In windows do this**

1. windows -> environment variables
2. under user variables -> path -> edit -> new
3. add C:\Program Files\Oracle\VirtualBox
4. click ok and reopen a terminal

**In mac**

You should have it by default after installing virtualbox but if you don't have do this

```bash
open -e ~/.zshrc

# paste this into zshrc
export PATH="/Applications/VirtualBox.app/Contents/MacOS:$PATH"

# reload zsh
source ~/.zshrc

# check VBoxManage
VBoxManage --version
```

## Manage disk size

```bash
# list hdd hard drives
VBoxManage list hdds

VBoxManage showmediuminfo disk <UID or path>
```

This shows your disks capacity, size on disk and if it is dynamic or not. Dynamic means it will grow to take more space on your hosts disk. However to reclaim space you need to go into the VM and fill all available space with zeros

```bash
# first check available space
df -h

sudo dd if=/dev/zero of=/zerofile bs=1M

df -h

# removes the zerofile
sudo rm /zerofile

df -h
```

The first command can be broken up like this

- dd - low lvl copy tool
- if=/dev/zero - input file is special file zero which produces endless stream of zero bytes
- of=/zerofile - output file that keeps growing with zero bytes
- bs=1M - block size 1M making dd copy 1M of zeros each time

After you've run these commands - shutdown the VM and run the following on your host machine to reclaim the space. You need to do this as a dynamically allocated VDI only grows and the VDI file on the host doesn't shrink automatically.

```bash
VBoxManage modifymedium disk "<UUID or path>" --compact
```

## List VMs

```bash
VBoxManage list vms
VBoxManage list runningvms
```

## Check vm information

Get details on VMs

```bash
# get details
VBoxManage showvminfo "vm_name"

# find network interface card (NIC)
VBoxManage showvminfo "vm_name" | grep -i nic

```

## Clone a VM

Shutdown your VM and then run this to clone it

```bash
VBoxManage clonevm "<your_vm_name>" --name "oracle_linux_nfs_server" --register
```
