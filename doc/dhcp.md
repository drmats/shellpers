# DHCP on a single interface




## no network manager and simple masquerade

```
nmcli device disconnect enp6s0f2u2
nmcli device set enp6s0f2u2 managed no

ip link set enp6s0f2u2 up
ip -4 addr flush dev enp6s0f2u2
ip addr add 192.168.100.13/24 dev enp6s0f2u2

systemctl stop firewalld
echo 1 > /proc/sys/net/ipv4/ip_forward
iptables -t nat -A POSTROUTING -o wlo1 -j MASQUERADE

dnsmasq \
  --conf-file=/dev/null \
  --no-daemon \
  --port=0 \
  --interface=enp6s0f2u2 \
  --bind-interfaces \
  --dhcp-authoritative \
  --dhcp-range=192.168.100.100,192.168.100.200,255.255.255.0,12h \
  --dhcp-option=option:netmask,255.255.255.0 \
  --dhcp-option=option:router,192.168.100.13 \
  --dhcp-option=option:dns-server,8.8.8.8 \
  --log-dhcp

ip -4 addr flush dev enp6s0f2u2
nmcli device set enp6s0f2u2 managed yes
```
