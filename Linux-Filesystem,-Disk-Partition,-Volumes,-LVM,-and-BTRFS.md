# Linux Filesystem, Disk Partition, Volumes, LVM, and BTRFS

## Filesystem Basics

### `ls` command
- List files and directories: `ls`
- List all files and directories (including hidden ones): `ls -a`
- Long listing format (permissions, ownership, size, and modification time): `ls -l`

### `cd` command
- Change to home directory: `cd`
- Change to a specific directory: `cd <directory_path>`
- Change to previous directory: `cd -`

### `mkdir` command
- Create a directory: `mkdir <directory_name>`

### `touch` command
- Create an empty file: `touch <file_name>`

### `cp` command
- Copy a file: `cp <source_file> <destination_file>`
- Copy a directory (recursively): `cp -r <source_directory> <destination_directory>`

### `mv` command
- Move a file: `mv <source_file> <destination_file>`
- Move a directory (recursively): `mv <source_directory> <destination_directory>`

### `rm` command
- Remove a file: `rm <file_name>`
- Remove a directory (recursively): `rm -r <directory_name>`
- Force removal (no prompt): `rm -f`

## Disk Partition and Volumes

### `lsblk` command
- Show block devices: `lsblk`

### `fdisk` command
- Display partition table: `fdisk -l <device_name>`
- Create a new partition: `fdisk <device_name>`
- Delete a partition: `fdisk <device_name>`
- Write the partition table to disk: `fdisk <device_name>`

### `parted` command
- Display partition table: `parted <device_name> print`
- Create a new partition: `parted <device_name> mkpart <partition_type> <start> <end>`
- Delete a partition: `parted <device_name> rm <partition_number>`
- Resize a partition: `parted <device_name> resizepart <partition_number> <new_end>`
- Format a partition: `mkfs.<filesystem_type> <partition_name>`

### `blkid` command
- Display UUID and other information about partitions: `blkid`

## LVM

### `pvcreate` command
- Create a physical volume: `pvcreate <device_name>`

### `vgcreate` command
- Create a volume group: `vgcreate <vg_name> <device_name>`

### `lvcreate` command
- Create a logical volume: `lvcreate -n <lv_name> -L <size> <vg_name>`

### `lvresize` command
- Resize a logical volume: `lvresize -L +<size> <lv_name>`
- Shrink a logical volume: `lvresize -L -<size> <lv_name>`

### `lvs` command
- Display logical volume information: `lvs`

### `mount` command
- Mount a filesystem: `mount <partition_name> <mount_point>`

### `umount` command
- Unmount a filesystem: `umount <mount_point>`

## BTRFS

### `mkfs.btrfs` command
- Create a BTRFS filesystem: `mkfs.btrfs <device_name>`

### `btrfs` command
- Create a subvolume: `btrfs subvolume create <subvolume_name>`
- Delete a subvolume: `
