# Linux Networking Commands

## Basic Network Configuration

### `ip` command
- Display IP addresses assigned to network interfaces: `ip addr show`
- Show routing table: `ip route show`
- Add IP address to an interface: `ip addr add <ip_address>/<mask> dev <interface_name>`
- Bring an interface up or down: `ip link set <interface_name> up/down`

### `ifconfig` command
- Display IP addresses assigned to network interfaces: `ifconfig`
- Bring an interface up or down: `ifconfig <interface_name> up/down`

### DNS commands
- Lookup DNS information for a hostname: `nslookup <hostname>`
- Lookup DNS information for a hostname with more details: `dig <hostname>`

## Firewall Configuration

### `iptables` command
- Allow incoming SSH traffic: `iptables -A INPUT -p tcp --dport ssh -j ACCEPT`
- Block incoming HTTP traffic from a specific IP address: `iptables -A INPUT -s <ip_address> -p tcp --dport http -j DROP`
- List all iptables rules: `iptables -L`

### `firewalld` command
- Check firewall status: `systemctl status firewalld`
- Start the firewall service: `systemctl start firewalld`
- Enable firewall service to start at boot time: `systemctl enable firewalld`
- Open port for HTTP traffic: `firewall-cmd --add-service=http --permanent`
- Reload firewall configuration: `firewall-cmd --reload`
