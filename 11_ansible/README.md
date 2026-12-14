# Ansible

<a href="https://youtu.be/mImXSFJjwm4" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/linux/ansible.png?raw=true" alt="vagrant iac" width="600">
</a>

## Setup ansible

### mac

Install ansible on mac

```bash
brew install ansible
ansible --version
```

For ARM based chips, it's not possible to create virtualbox VM using Vagrant without nictype2 virtio.

```yaml
# for arm chip mac
# if you use intel mac or windows - comment away these coming 3 lines
c.vm.provider "virtualbox" do |vb|
vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
end
```

However this hinders internet connection for the VM. To solve this we create the following config

```bash
sudo mkdir -p /etc/vbox
cd /etc/vbox
sudo vim networks.conf

# add the following line
* 192.168.56.0/24
```

### windows

Ansible doesn't run natively on windows, it needs a unix-based system such as mac os and linux. So we'll need to install wsl first and ubuntu.

Open up powershell as administrator

```bash
wsl --install
```

No inside of wsl run

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible

ansible --version
```

## SSH keys windows 

This is only for windows users as the ssh keys will have too permissive permissions for ansible. So start with copying the private key for server and client. In a linux VM such as Ubuntu via wsl in windows do the following  

```bash
mkdir ~/.ssh
cp .vagrant/machines/nfs-server-iac/virtualbox/private_key ~/.ssh/server_key
cp .vagrant/machines/nfs-client-iac/virtualbox/private_key ~/.ssh/client_key

# restrict permissions
chmod 600 ~/.ssh/server_key 
chmod 600 ~/.ssh/client_key 
```

Now update your inventory ansible_ssh_private_key_file to point towards these new keys

```bash
nfs-server-iac ansible_host=192.168.56.10 ansible_ssh_private_key_file=~/.ssh/server_key
nfs-client-iac ansible_host=192.168.56.11 ansible_ssh_private_key_file=~/.ssh/client_key
```


## Run ansible

```bash
ansible-playbook -i inventory.ini nfs.yml
```

## Read more

- [windows ansible guiode](https://medium.com/@redswitches/how-to-install-ansible-on-windows-1d26526fe40f)