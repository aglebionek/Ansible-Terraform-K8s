# Linux Namespaces Basics [WIP]

## Docker Namespace Example
When running a docker container, we execute an initial command to be run in the container. For example,

```bash
node ./server.js
```

This command is a process inside the container with PID 1.
However, this process is also visible on the host machine. You can look for it by running `ps aux | grep node`.
The process on the host will have a different PID than the one inside the container.
This is because the container has its own PID namespace, which is separate from the host's PID namespace.

## Some terminology
- ARP Table - a table mapping IP addresses to MAC addresses. It is used by the kernel to determine the MAC address of a device on the same subnet.
- NIC - Network Interface Controller, a hardware component that connects a computer to a network. It can be physical or virtual.
- MAC address - a unique identifier assigned to a network interface controller (NIC) for use as a network address in communications within a network segment.

## Networking Namespace Example
