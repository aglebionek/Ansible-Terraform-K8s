# Linux Networking Basics [DONE]

## Some terminology
- Default gateway - if a packet is sent to an IP not available in the local subnet, it goes to the default gateway.
- IP forwarding - the ability of a device to forward packets from one interface to another. This is what turns a device into a router.


## Practical Example
Lets assume we have two subnets, with two linux devices, and a linux router in between. 
Our goal is to connect all the devices together, and give them access to the internet.

<img src="./images/basics_topology.png" alt="Network Topology" width="600" />

### 1. First, lets define our subnets and devices:

- Subnet A:
  - Subnet IP range: 192.168.1.0/24
  - Default gateway: 192.168.1.1
  - Interface (local): eth0
  - Interface (router): eth0
  - Device A: 192.168.1.11
  - Device B: 192.168.1.12

- Subnet B:
  - Subnet IP range: 192.168.2.0/24
  - Default gateway: 192.168.2.1
  - Interface (local): eth0
  - Interface (router): eth1
  - Device C: 192.168.2.11
  - Device D: 192.168.2.12

- Router:
  - Interface (Subnet A): eth0
  - Interface (Subnet B): eth1
  - Interface (Internet): eth2
  - IP address (Subnet A): 192.168.1.1
  - IP address (Subnet B): 192.168.2.1
  - IP address (Internet): <ROUTER_PUBLIC_IP>

### 2. Set the interfaces, IP addresses and default gateways on each device:

```bash
sudo ip link set eth0 up
sudo ip addr add <IP_ADDRESS>/<SUBNET_MASK> dev <INTERFACE>
sudo ip route replace default via <GATEWAY_IP>
```

### 3. Setup the router interfaces and enable IP forwarding:

```bash
sudo ip link set eth0 up
sudo ip link set eth1 up
sudo ip link set eth2 up

sudo ip addr add 192.168.1.1/24 dev eth0
sudo ip addr add 192.168.2.1/24 dev eth1
sudo ip addr add <ROUTER_PUBLIC_IP>/<SUBNET_MASK> dev eth2

sudo ip addr replace default via <ROUTER_PUBLIC_GATEWAY> dev eth2
sudo sysctl -w net.ipv4.ip_forward=1 # Enable forwarding IPv4 packets, turning the device into a router
```

### 4. Setup NAT on the router to allow devices in both subnets to access the internet. 
What it does is to replace the source IP address of packets leaving the router with the router's public IP address, so that the return traffic can find its way back to the router and then to the originating device. Without it, the source IP would be the internal IP of the device, which is not routable on the internet.

```bash
sudo iptables -t nat -A POSTROUTING -o eth2 -j MASQUERADE
```