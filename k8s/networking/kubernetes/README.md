# Cluster networking [WIP]
Different networking solutions are available for Kubernetes clusters. This document provides an overview of the networking options and how to configure them.

## Ports in a Kubernetes cluster
Kubernetes uses several ports for communication between its components. The following table lists the default ports used by Kubernetes:

https://kubernetes.io/docs/reference/networking/ports-and-protocols/

<img src="./images/ports.png" alt="ports" width="600" />


## Useful networking commands

- `ip link`: Show and manipulate network interfaces.
- `ip addr`: Show and manipulate IP addresses.
- `ip route`: Show and manipulate routing tables.
- `arp`: Show and manipulate the ARP table.
- `route`: Show and manipulate the routing table.
- `netstat`: Show network connections, routing tables, interface statistics, masquerade connections, and multicast memberships.
- `cat /proc/sys/net/ipv4/ip_forward`: Check if IP forwarding is enabled (1) or disabled (0).

## Networking options

1. **Flannel**: A simple and easy-to-use overlay network that provides a layer 3 network fabric for containers. It is suitable for small to medium-sized clusters.
2. **Calico**: A networking and network security solution for containers. It provides a layer 3 network fabric and supports network policies for fine-grained control over traffic.
3. **Weave**: A resilient and easy-to-use network that provides a layer 2 network fabric for containers. It is suitable for clusters of any size.