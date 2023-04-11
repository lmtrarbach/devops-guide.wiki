IP addressing is the process of assigning unique numerical addresses to devices on a network, while subnetting involves dividing a larger network into smaller subnetworks.

IP addresses are 32-bit binary numbers, typically represented in dotted decimal notation, e.g., 192.168.0.1.
The IPv4 address space is limited to 4.3 billion addresses, and is being replaced by the IPv6 address space, which allows for over 340 undecillion unique addresses.
Subnetting involves dividing a larger network into smaller subnetworks, which can improve network efficiency and security.
Subnets are identified by their subnet masks, which determine which bits of an IP address are used to identify the network and which are used to identify the host.
Subnetting can be done using Classless Inter-Domain Routing (CIDR), which allows for flexible allocation of IP addresses.
```mermaid
graph LR
A[Network] -- Subnet 1 --> B(Subnet 1)
A -- Subnet 2 --> C(Subnet 2)
B -- Hosts --> D{Hosts}
C -- Hosts --> E{Hosts}
```