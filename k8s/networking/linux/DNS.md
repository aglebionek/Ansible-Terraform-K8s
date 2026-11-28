# Linux DNS Basics [DONE]

## Some terminology
- DNS - Domain Name System, a hierarchical and decentralized naming system for computers, services, or other resources connected to the internet or a private network. It translates human-readable domain names to machine-readable IP addresses.
- DNS server - a server that contains a database of public IP addresses and their associated hostnames, and in most cases serves to resolve, or translate, those names to IP addresses as requested.


## Practical Example
Let's assume we have one subnet with ten Linux devices. Nine provide services, and the tenth runs **CoreDNS** as the local DNS server. Our goal is to reach devices by name, such as `backend` or `db`, and still resolve internet names like `google.com`.

<img src="./images/dns_topology.png" alt="Network Topology" width="600" />

### 1. Define the subnet and devices

- **Subnet** `192.168.1.0/24`
- **Default gateway** `192.168.1.1` on the existing internet router
- **Local DNS server** `192.168.1.100`
- **Local DNS domain** `home.arpa`

| Device | IP address | DNS name |
|---|---|---|
| Backend | `192.168.1.10` | `backend.home.arpa` |
| Frontend | `192.168.1.11` | `frontend.home.arpa` |
| Database | `192.168.1.12` | `db.home.arpa` |
| Telemetry | `192.168.1.13` | `telemetry.home.arpa` |
| Cache | `192.168.1.14` | `cache.home.arpa` |
| Message queue | `192.168.1.15` | `queue.home.arpa` |
| Storage | `192.168.1.16` | `storage.home.arpa` |
| Monitoring | `192.168.1.17` | `monitoring.home.arpa` |
| Backup | `192.168.1.18` | `backup.home.arpa` |
| DNS | `192.168.1.100` | `dns.home.arpa` |

Give each device its address with a `/24` prefix and use `192.168.1.1` as its default gateway. The gateway handles internet traffic. The DNS server handles name lookups.


### 2. Configure the local DNS server

Install coreDNS on the DNS server:

```
curl -LO https://github.com/coredns/coredns/releases/download/v1.12.4/coredns_1.12.4_linux_amd64.tgz
tar -zxf coredns_1.12.4_linux_amd64.tgz
```

Configure the IP addresses and names in /etc/hosts:

```
192.168.1.10 backend.home.arpa
192.168.1.11 frontend.home.arpa
192.168.1.12 db.home.arpa
192.168.1.13 telemetry.home.arpa
192.168.1.14 cache.home.arpa
192.168.1.15 queue.home.arpa
192.168.1.16 storage.home.arpa
192.168.1.17 monitoring.home.arpa
192.168.1.18 backup.home.arpa
192.168.1.100 dns.home.arpa
```

Create and configure the Corefile for CoreDNS:

```
sudo mkdir -p /etc/coredns
sudoedit /etc/coredns/Corefile
```

```
.:53 { # On port 53, listen on all interfaces
    bind 192.168.1.100 # Bind to the local DNS server IP address

    hosts /etc/hosts { # Serve local names from /etc/hosts
        reload 1m # Reload the hosts file every minute
        fallthrough # If a name is not found in /etc/hosts, fall through to the next plugin
    }

    forward . /etc/resolv.conf { # Forward all other queries to the internet DNS servers defined in /etc/resolv.conf
        max_concurrent 1000
    }

    cache 30 # Cache responses for 30 seconds
    log # Log all queries to stdout
    errors # Log errors to stdout
}
```

### 3. Configure the clients

On each hosts, configure the DNS settings to use the local DNS server. Edit `/etc/resolv.conf` to point to the local DNS server and set the search domain:

```
nameserver 192.168.1.100
search home.arpa # This allows us to skip the domain when looking up local names, e.g., `ping backend` instead of `ping backend.home.arpa`
nameserver 1.1.1.1 
```

### 4. Configure the name resolution order (optional)

Each client can have custom rules for name resolution in their own local /etc/hosts.
We might want to select which one has priority, our DNS server or the local /etc/hosts file. 

This is done by editing `/etc/nsswitch.conf` and changing the `hosts` line:

```
hosts: files dns # Files first, then DNS
```

### 5. Verification

Useful commands to verify the setup:

```bash
# CoreDNS status and startup
sudo systemctl status coredns
sudo systemctl start coredns

# Ping local devices by name
ping backend
ping db
ping db.home.arpa

# nslookup to check DNS resolution
nslookup backend
nslookup google.com

# dig to check DNS resolution
dig backend
dig google.com
```