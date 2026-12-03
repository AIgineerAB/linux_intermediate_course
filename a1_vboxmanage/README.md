# Appendix 1 - VBoxManage 

<a href="" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/FOLDER_NAME/.png?raw=true" alt="DESCRIPTION" width="600">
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

Shutdown your VM and then run this to clone it

```bash
VBoxManage clonevm "<your_vm_name>" --name "oracle_linux_nfs_server" --register
```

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


