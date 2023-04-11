# Linux Bridges and Interfaces

## Bridges

### `brctl` command
- Show bridge information: `brctl show`
- Create a bridge: `brctl addbr <bridge_name>`
- Add an interface to a bridge: `brctl addif <bridge_name> <interface_name>`
- Remove an interface from a bridge: `brctl delif <bridge_name> <interface_name>`
- Delete a bridge: `brctl delbr <bridge_name>`

### `bridge-utils` package
- Install the package: `apt-get install bridge-utils`
- Show bridge information: `bridge link show`

## Interfaces

### `ifup` command
- Bring an interface up: `ifup <interface_name>`
- Bring all interfaces up: `ifup -a`

### `ifdown` command
- Bring an interface down: `ifdown <interface_name>`
- Bring all interfaces down: `ifdown -a`

### `ip` command
- Show interface information: `ip link show`
- Assign IP address to an interface: `ip addr add <ip_address>/<mask> dev <interface_name>`
- Remove IP address from an interface: `ip addr del <ip_address>/<mask> dev <interface_name>`
- Set the MTU of an interface: `ip link set mtu <MTU> dev <interface_name>`
