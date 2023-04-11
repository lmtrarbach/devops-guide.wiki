# Linux Services

## Service Management

### Systemd

- Start a service: `sudo systemctl start <service-name>`
- Stop a service: `sudo systemctl stop <service-name>`
- Restart a service: `sudo systemctl restart <service-name>`
- Enable a service: `sudo systemctl enable <service-name>`
- Disable a service: `sudo systemctl disable <service-name>`

## Kernel Management

### View Kernel Version

- View the kernel version: `uname -r`

### View Loaded Kernel Modules

- View loaded kernel modules: `lsmod`

### Load/Unload Kernel Modules

- Load a kernel module: `sudo modprobe <module-name>`
- Unload a kernel module: `sudo modprobe -r <module-name>`