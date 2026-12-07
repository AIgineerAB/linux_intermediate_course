# Vagrant to provision virtualbox VMs

<a href="https://youtu.be/RjSCvVZY_oI" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/linux/vagrant.png?raw=true" alt="vagrant iac" width="600">
</a>

## Setup

Install vagrant in mac

```bash
brew install --cask vagrant
brew install --cask virtualbox
```

and in windows - download the [installer here](https://developer.hashicorp.com/vagrant/install#windows)

Install ansible collection

```bash
ansible-galaxy collection install ansible.posix
```

Go into the folder of your Vagrantfile and run

```bash
vagrant up
```

Then ssh into your vm

```bash
vagrant ssh nfs-server-iac
```

Clean up the VMs

```bash
vagrant destrof -f
```

## Useful vagrant commands

```bash
# creates/starts all VMs
vagrant up

# just start one
vagrant up <vm_name> 

# shuts down VMs and keeping their states and disks
vagrant halt 

# check status
vagrant status

# status on all vagrant vms in my machine
vagrant global-status

# ssh into a vm 
vagrant ssh <vm_name>


# delete VMs
vagrant destroy -f
```
