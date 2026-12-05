# Firewall

<a href="https://youtu.be/lk7p6JpaBZ4" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/linux/firewall.png?raw=true" alt="firewall in linux" width="600">
</a>

A firewall is a system that controls network traffic by allowing or disallowing packets based on a set of rules. The linux daemon firewalld 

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

# make it permanent
sudo firewall-cmd --permanent --add-service=http

# remove the service from firewall
sudo firewall-cmd --permanent --remove-service=http

# since we are not using cockpit we can remove it from the services
# reduce exposed ports
sudo firewall-cmd --permanent --remove-service=cockpit
```

## Zones and services

Zones are predefined sets of filtering rules - here is a table of different zones from lowest trust level to highest.

| Zone         | Trust Level   | Short Explanation                                         |
| ------------ | ------------- | --------------------------------------------------------- |
| **drop**     | Lowest        | Drops all incoming traffic silently, with no reply.       |
| **block**    | Very low      | Rejects incoming traffic with an ICMP message.            |
| **public**   | Low (default) | Untrusted networks; only selected services allowed.       |
| **external** | Low           | For NAT/masquerading routers; limited incoming traffic.   |
| **dmz**      | Low-medium    | Public-facing servers isolated from the internal network. |
| **work**     | Medium        | Mostly trusted office network.                            |
| **home**     | Medium-high   | Mostly trusted home network.                              |
| **internal** | High          | Trusted internal network.                                 |
| **trusted**  | Highest       | Accepts all traffic.                                      |

So zones are basically different trust levels. A service is what's allowed and it must be added to a zone in order for it open its ports for receiving and sending network packets. Open only the services you need -> **principle of least privilege**.

Display info about zones

```bash
sudo firewall-cmd --get-default

sudo firewall-cmd --get-zones

sudo firewall-cmd --get-active-zones

# details in specific zone
sudo firewall-cmd --list-all --zone=public
```

## Read more 👓

From oracle linux docs

- [controlling firewalld service](https://docs.oracle.com/en/operating-systems/oracle-linux/9/firewall/firewall-ControllingtheFirewallService.html)
- [zons and services](https://docs.oracle.com/en/operating-systems/oracle-linux/9/firewall/firewall-AboutZonesandServices.html#ol-fwl-zones-svcs)
- [configuring firewalld zones](https://docs.oracle.com/en/operating-systems/oracle-linux/9/firewall/firewall-ConfiguringfirewalldZones.html#ol-config-firewall)
- [creating customized zones](https://docs.oracle.com/en/operating-systems/oracle-linux/9/firewall/firewall-CreatingCustomizedZonesforFirewallImplementation.html#ol-custom-cli)