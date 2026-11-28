# Networking in Docker [WIP]
Docker uses Linux namespaces and cgroups to provide isolation for containers. Each container has its own network namespace, which means it has its own network interfaces, IP addresses, routing tables, and firewall rules. This allows containers to communicate with each other and the outside world while remaining isolated from the host system.

## Port mapping
In Docker, you can map a host port to a container port `docker run -p <host_port>:<container_port> <image_name>`.
This allows you to access services running inside the container from the host machine or other devices on the network.
To do this, Docker uses iptables to create rules that forward traffic from the host port to the container port.

Example mapping command:
```bash
iptables \
-t nat \                                         
-A PREROUTING \                                  
-p tcp \                                         
--dport <host_port> \                            
-j DNAT \                                        
--to-destination <container_ip>:<container_port>
```

## Docker Networking Modes
Docker provides several networking modes for containers:
- Bridge network - a default network created by Docker that allows containers to communicate with each other and the host system. It uses a virtual bridge to connect containers to the host network.
- Overlay network - a network that allows containers running on different Docker hosts to communicate with each other. It uses a virtual network overlay on top of the host network, allowing containers to communicate as if they were on the same network.
- Host network - a network mode that allows containers to share the host's network stack. In this mode, the container uses the host's network directly, without any isolation.
- None network - a network mode that disables networking for the container. In this mode, the container has no network interfaces and cannot communicate with other containers or the outside world.

### Bridge Network
The bridge network acts as a virtual switch.
It connects containers to each other and to the host network using veth pairs.
Each container gets its own IP address and can communicate with other containers on the same bridge network.
You can see this network on the host by running `ip link` and looking for the `docker0` interface.
