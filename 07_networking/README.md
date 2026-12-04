# Networking 

**part 1 - Internet and OSI model**

<a href="https://youtu.be/Xqs2AmbASns" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/linux/internet.png?raw=true" alt="internet and OSI" width="600">
</a>

**part 2 - IP address**

<a href="https://youtu.be/FRKUUCwPpCw" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/linux/ip_address.png?raw=true" alt="ip addresses" width="600">
</a>

**part 3 - TCP/IP model**

<a href="https://youtu.be/POfSyswKXoQ" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/linux/tcp_ip.png?raw=true" alt="ip addresses" width="600">
</a>


## Test networks 

Try to ping an IP address such as your own VM or your host machine to see if it responds. Then try to ping a few websites

```
ping <ip_address>
ping apple.se
```



We'll need traceroute to check the route to a destination to see the network hops on the way.

```bash
sudo dnf install -y traceroute
```

You can try and send a traceroute to your own VM and also to your own host machine. Then try send it out to a host 

```bash
traceroute <ip_address>
traceroute google.com # check all hops between 
```

Use nslookup to check the ip address of a DNS (domain name service)

```bash
nslookup google.se
```

## Check specific port

Check if a specific port responds with nc. Here we check 

```bash
nc -vz -w 3 google.se 443
nc -vz 3 <your_ip> 22 # test default ssh port
```


## Other videos 📹

## Read more 👓
