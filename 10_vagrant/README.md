# Vagrant to provision virtualbox VMs

# Vagrant

<a href="" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/FOLDER_NAME/.png?raw=true" alt="DESCRIPTION" width="600">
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
