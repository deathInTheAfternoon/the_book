# Finale: internet access
We're going to create a small Layer 3 network. Each IP is within the inclusive range 192.168.10.0 - 192.168.10.15 (192.168.10.0/28). 

We shall create a single namespace with its own virtual NIC directly cabled to a Layer 2 switch. The host will be given a new virtual NIC that is also directly cabled to the switch. We will assign the following IPs: 192.168.10.0 (broadcast), 192.168.10.2 (red NIC) and 192.168.10.1 (host NIC).

We will construct the red namespace followed by a veth pair.
```bash
ip netns add red
ip link add red2br0 type veth peer name br02red
ip link set red2br0 netns red
ip netns exec red ip link set red2br0 up
```
Next, we're going to show what happens if you add a single IP to the veth device:
```bash
ip netns exec red ip address add 192.168.10.2/32 dev red2br0
```
Because CIDR range /32 has been specified then any attempted ping from red produces the following error:
```console
Error: Nexthop has invalid gateway.
PING 192.168.10.2 (192.168.10.2) 56(84) bytes of data.

--- 192.168.10.2 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1070ms

ping: connect: Network is unreachable
ping: connect: Network is unreachable
```
Running 'ip netns exec red ip address' shows a single IP in red's route table:
```console
ip netns exec red ip address
307: red2br0@if306: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state LOWERLAYERDOWN group default qlen 1000
    link/ether 26:b6:8d:53:f3:b8 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 192.168.10.2/32 scope global red2br0
       valid_lft forever preferred_lft forever

# Route table looks like this
routel
    target            gateway          source    proto    scope    dev         tbl
192.168.10.2              local    192.168.10.2   kernel     host   red2br0 local
```
When you associate a single IP with a NIC, there is only enough information to add an route table entry for a local loopback. One way past this is to add a direct route to every device that needs to be accessed - in our case we only access the host's NIC connected to the other end of the bridge:
```bash
ip netns exec red ip route add 192.168.10.1 dev red2br0
```

Now a ping from red to 192.168.0.1 will work fine (i.e. 'ip netns exec red ping -c1 192.168.10.1'). It works because we've manually added a direct route to the host's NIC:
```console
         target            gateway          source    proto    scope    dev tbl
   192.168.10.1                                                 link    red2br0 
   192.168.10.2              local    192.168.10.2   kernel     host    red2br0 local
```
## Subnets
Of course, we're not going to add a route every time a new host joins the Layer 3 network. Instead we use subnets:
```bash
ip netns exec red ip address add 192.168.10.2/28 dev red2br0
```
From this CIDR we calculate the IP of red's NIC (192.168.10.2) as well as a broadcast address for the subnet (lower bits 0 for this address range). The routing table now has a few more entries:
```console
#Route table
         target            gateway          source    proto    scope     dev  tbl
  192.168.10.0/ 28                    192.168.10.2   kernel     link red2br0 
   192.168.10.0          broadcast    192.168.10.2   kernel     link red2br0 local
   192.168.10.2              local    192.168.10.2   kernel     host red2br0 local
  192.168.10.15          broadcast    192.168.10.2   kernel     link red2br0 local
```
But what happens if the outgoing packet has destination address 8.8.8.8? We need a default (last resort) entry which can direct that packet to somewhere better able to handle such addresses. This destination is called a gateway as it connects our subnet to another. Without this, if you 'ping 8.8.8.8' you will get an immediate fail, something like 'Network is unreachable'. So let us add a default route to the routing table on red:
```shell
ip netns exec red ip route add default via 192.168.10.1
```
Essentially, we're forwarding this packet to the host's network stack.

TODO: hop from host's bridge NIC to eth0? Linux IP forwarding will accept packets on one interface and forward them out of another (https://unix.stackexchange.com/questions/14056/what-is-kernel-ip-forwarding). We're going to use NAT but this it not the only method (https://unix.stackexchange.com/questions/391193/how-to-forward-traffic-between-linux-network-namespaces)

# The full script
If the script does not work (the ping hangs) then check host's ip forwarding and NAT is turned on:
```bash
# Is it turned off?
sysctl net.ipv4.ip_forward
    net.ipv4.ip_forward = 0
# We need it on
sysctl -w net.ipv4.ip_forward=1

# Also, set up the following NAT entry. This means any packet from our subnet, 
# emanating from host's br0 interface, is NAT'd before being forwarded via eth0.
iptables -t nat -A POSTROUTING ! -o br0 -s 192.168.10.0/28 -j MASQUERADE
```


```bash
#!/bin/bash

if [ $(id -u) -ne 0 ]
then
    echo Please run as privileged user.
    exit 1
fi

# We're going to host in CIDR range 192.168.10.0 - 192.168.10.15 (192.168.10.0/28)
# Red NIC = 192.168.10.2. Host NIC = 192.168.10.1. Each NIC is cabled to Layer 2 switch.

ip netns add red
ip link add red2br0 type veth peer name br02red
ip link set red2br0 netns red
ip netns exec red ip link set red2br0 up
ip netns exec red ip address add 192.168.10.2/28 dev red2br0
ip netns exec red ip link
ip netns exec red ip route add default via 192.168.10.1

ip netns exec red routel

ip link add name br0 type bridge
ip link set dev br0 up
ip link set br02red master br0
ip link set br02red up
ip address add 192.168.10.1/28 brd - dev br0

ping -c1 -w2 192.168.10.2
ip netns exec red ping -c1 192.168.10.1
ip netns exec red ping -c1 8.8.8.8

ip netns del red
ip link del br0
```
