# Firewall 

<a href="" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/FOLDER_NAME/.png?raw=true" alt="DESCRIPTION" width="600">
</a>


## Useful commands 

By default the firewalld service is enabled and it is controlled by systemctl. 

```bash
# check if it is running and enabled 
sudo systemctl status firewalld

# this disables it - can still be in running state, but just doesn't start again after boot
sudo systemctl disable firewalld

# enables it -> creates a symlink for systemd to start
sudo systemctl enable firewalld 
```

Now use the the command line interface (CLI) firewall-cmd to interface with the firewalld service 

```bash
sudo firewall-cmd --state

sudo firewall-cmd --list-all

# predefined services the firewalld knows about
sudo firewall-cmd --get-services

# opens up a port (80/tcp) temporarily - disappears after boot
# open up means incoming traffic to that port is allowed so that the packets can reach the applications listening to that port
sudo firewall-cmd --add-service=http

# list the services allowed -> you should see http
sudo firewall-cmd --list-services

# you should see port 80/tcp here
sudo firewall-cmd --info-service=http

# you see there is no http now
sudo firewall-cmd --reload

# make it permaent ...

```



## Read more 👓

From oracle linux docs
- [controlling firewalld service](https://docs.oracle.com/en/operating-systems/oracle-linux/9/firewall/firewall-ControllingtheFirewallService.html)
- 