# Building a Routed Network in Linux

## Introduction

The goal of this individual assignment was to build a small network environment from scratch using Linux. The setup consisted of four virtual machines divided into two separate networks, with one router/firewall for each network.

Both networks needed to receive their IP configuration automatically through DHCP, access the internet, and communicate with each other. The firewall rules were also restricted: only ICMP (ping) and SSH traffic were allowed between the two local networks. The configuration had to keep working after rebooting the virtual machines.

I completed the extended version of the assignment, using **BGP with FRRouting (FRR)** to exchange routes between the routers instead of configuring static routes.

## Network setup

I created four virtual machines:

- **VM1:** End device on `localnet1`
- **VM2:** Ubuntu Server acting as the router and firewall for `localnet1`
- **VM3:** End device on `localnet2`
- **VM4:** Kali Linux acting as the router and firewall for `localnet2`

The networks were connected as follows:

| Network | Subnet | Purpose |
|---|---|---|
| `localnet1` | `192.168.33.0/24` | First local network |
| `localnet2` | `10.13.37.0/24` | Second local network |
| `routerconnect` | `172.16.32.0/24` | Connection between the two routers |

Each router had three network interfaces: one connected to its local network, one connected to the other router through `routerconnect`, and one using NAT for internet access.

<img width="835" height="692" alt="Skärmbild 2026-12-26 225500" src="https://github.com/user-attachments/assets/da440539-4a47-444f-9572-e7c75b6439bd" />

## What I did

### 1. Configured the virtual networks and interfaces

I created the three virtual networks in VMware and connected the four VMs according to the network topology. I configured static IP addresses on the router interfaces so that the routers could communicate over `routerconnect` and act as gateways for their respective local networks.

### 2. Set up DHCP with Kea

I installed and configured the Kea DHCP server on both routers.

Each DHCP server was configured to:

- Hand out addresses from the correct local subnet.
- Provide the router's local IP address as the default gateway.
- Provide DNS server addresses.
- Assign a domain name for the local network.

This allowed VM1 and VM3 to obtain their network configuration automatically, without manually setting their IP addresses.

### 3. Configured routing with BGP and FRRouting

Because I completed the extended version of the assignment, I used FRRouting (FRR) and BGP to exchange routes between the two routers.

I configured a separate BGP autonomous system on each router and established a BGP neighbour relationship over the `routerconnect` network. I also used prefix lists to control which local network routes were accepted and advertised.

Once the BGP neighbours were established and the routes were exchanged, the two local networks could find routes to each other without manually adding static routes.

### 4. Configured IP forwarding, NAT and firewall rules

I enabled IPv4 forwarding on both routers so they could pass traffic between their network interfaces.

I used `iptables` to configure the firewall and NAT:

- Set restrictive default policies for incoming and forwarded traffic.
- Allowed established and related connections.
- Allowed SSH and ICMP traffic between the local networks.
- Added forwarding rules for traffic that needed to reach the internet.
- Used masquerading (MASQUERADE) to provide internet access through the routers' NAT interfaces.

The firewall rules were configured separately on each router to control traffic in both directions.

### 5. Tested connectivity and persistence

I tested the setup from the different virtual machines. This included checking interface addresses and routing tables, testing internet connectivity with both an IP address and a domain name, and pinging between the two local networks.

I also checked that the services and network configuration remained functional after rebooting the VMs. The final screenshots and configuration files were collected and organised by virtual machine.

## What I learned

This lab brought several networking concepts together and made me work with how they interact in a real setup.

- **DHCP:** I learned how to configure Kea to provide clients with IP addresses, gateways and DNS settings, rather than configuring each client manually.
- **Routing and BGP:** I got practical experience with FRRouting, BGP neighbours, autonomous systems and prefix lists. It helped me understand how routers can exchange network routes dynamically.
- **IP forwarding and NAT:** I learned how a Linux machine can act as a router and how masquerading allows devices on a private network to access the internet.
- **Firewalls:** I got more familiar with controlling traffic using chains, policies, interfaces, protocols, source and destination addresses, and connection states.
- **Troubleshooting:** I learned how important it is to check the interfaces, IP addresses, routing tables and firewall rules systematically. A small mistake in one place can affect connectivity across the whole setup.

And one lesson deserves a special mention: **iptables is considerably more confusing than UFW.** There are a lot of flags, chains and options to keep track of, and at times it felt like the command line was testing me personally. But once I finally understood what the flags meant and how the rules fitted together, it was genuinely satisfying. I may have had to stare at a few commands for a while, but getting them to work felt like a small victory.

Overall, the lab gave me a much better understanding of how DHCP, routing, BGP, NAT and firewall rules work together to create a functioning network.
