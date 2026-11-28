# Ip Tables in Linux [DONE]
Network Address Translation (NAT). It's a way to modify IP packets as they reach or leave a device.
In Linux, NAT is usually done with iptables. It's a table of rules that specifies how to handle packets.
The Linux kernel automatically applies those rules to the packets as they pass through the device.

## An example packet
```
14:32:08.124561 IP 192.168.1.30.51512 > 192.168.1.20.8080:
    Flags [S], seq 183490721, win 64240,
    options [mss 1460,sackOK,TS val 982310 ecr 0,nop,wscale 7], length 0
```
The important parts of this packet are:
- Source IP: 192.168.1.30, port 51512
- Destination IP: 192.168.1.20, port 8080
- Protocol: TCP (indicated by the flags [S] for SYN)
- length: 0 (payload length)

## Example iptables rule
In Docker, you can map a host port to a container port `docker run -p <host_port>:<container_port> <image_name>`.
This allows you to access services running inside the container from the host machine or other devices on the network.
To do this, Docker uses iptables to create rules that forward traffic from the host port to the container port.

Example mapping command:
```
iptables \
-t nat \                                         # -t nat - specifies the NAT table
-A PREROUTING \                                  # -A PREROUTING|POSTROUTING*
-p tcp \                                         # -p tcp - specifies the protocol (TCP in this case)
--dport <host_port> \                            # --dport <host_port> - destination port on the host machine
-j DNAT \                                        # -j DNAT|SNAT|MASQUERADE**
--to-destination <container_ip>:<container_port>
```

### * -A specifies the **chain**, meaning the order of the rules.
- PREROUTING means the rule is applied before routing decisions are made, the moment the packet arrives at the host machine.
- POSTROUTING means the rule is applied after routing decisions are made, just before the packet leaves the host machine.

So this rule could be read as:

Create an *iptables* rule in the *-table NAT*, that *-At PREROUTING (Arrival)*, for packets using the *-protocol TCP*, we should perform a *-job of changing the packet destination (-j DNAT)* by modifying the *--destination port <host_port>* *--to-destination <container_ip>:<container_port>*.

### ** -j specifies the job to do (the operation to perform on the packet).
- DNAT means to change the destination address of the packet.
- SNAT means to change the source address of the packet.
- MASQUERADE meant to replace the source address to the address of the outgoing interface. Basically, you replace local IP with public IP, so the response can find its way back to the host machine.