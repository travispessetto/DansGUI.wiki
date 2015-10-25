## External Raspberry Pi

These are instructions to make your OpenWRT go through a raspberry pi with DansGuardian and SQUID installed

### Configure OpenWRT

* Make sure to give your raspberry pi a static ip address
* Then in all notes change 192.168.1.100 to your raspberry pi's address

Add the following configuration to /etc/firewall.usr (I use vi to do this)

```sh
iptables -t nat -A PREROUTING -i br-lan -p tcp --dport 80 -d 192.168.1.1 -j ACCEPT
iptables -t nat -A PREROUTING -i br-lan ! -s  192.168.1.100 -p tcp --dport 80 -j DNAT --to 192.168.1.100:8080
iptables -t nat -A POSTROUTING -o br-lan -s 192.168.1.0/24 -d 192.168.1.100 -j SNAT --to 192.168.1.1
iptables -I FORWARD -s 192.168.1.0/24 -d 192.168.1.100 -i br-lan -p tcp --dport 8080 -j ACCEPT
```

### Configure Raspberry Pi

Install dansguardian and squid
```
apt-get install dansguardian squid
```

Edit the contents of /etc/dansguardian/dansguardian.conf

* remove the line saying unconfigured after you have configured and restart dansguardian

Edit the contents of /etc/squid/squid.conf as shown below

Make sure to add the following to the section containing http_access

```sh
http_access allow localnet
```
Change:

```sh
acl localnet src 192.168.0.0/16
```

To 

```sh
acl localnet src 192.168.1.0/24
```

restart squid
