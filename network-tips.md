## How to ping IPv6 addresses[#](https://www.hacksparrow.com/networking/ping-ipv6-address.html#how-to-ping-ipv6-addresses)
The command for pinging IPv6 address is ping6. Let's ping localhost using its IPv6 address:

```sh
$ ping6 ::1
PING6(56=40+8+8 bytes) ::1 --> ::1
16 bytes from ::1, icmp_seq=0 hlim=64 time=0.053 ms
16 bytes from ::1, icmp_seq=1 hlim=64 time=0.120 ms
^C
--- ::1 ping6 statistics ---
2 packets transmitted, 2 packets received, 0.0% packet loss
round-trip min/avg/max/std-dev = 0.053/0.086/0.120/0.034 ms
In Windows just specify the -6 flag of the ping command. Eg: ping -6 ::1
Now let's try pinging an external IPv6 address. Let's ping facebook.com's IPv6 address (2a03:2880:f12f:83:face:b00c::25de).

$ ping6 2a03:2880:f12f:83:face:b00c::25de
ping6: UDP connect: No route to host
"ping6: UDP connect: No route to host?"
```

We will need to specify the network interface. On Macs, it will either be en1 or en0. On Linux, it is very likely eth0.

```sh
$ ping6 -I en1 2a03:2880:f12f:83:face:b00c::25de

```
In case, you get "ping6: sendmsg: No route to host", something in your system or router needs to be configured for IPv6. Once configured, you will be able to ping IPv6 addresses using ping6.