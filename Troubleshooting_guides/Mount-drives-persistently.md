# How to mount drives persistently using fstab

## Mounting

1. Create mount directory: `mkdir /mnt/example`
2. Find out the UUID and device name using `sudo blkid` which gives output like this: `/dev/nvme1n1: LABEL="Steam2" UUID="71f219aa-43de-4ffe-8f87-70ac70eb1636" BLOCK_SIZE="4096" TYPE="ext4"`
3. Add entry to `fstab` similar to this: `UUID=71f219aa-43de-4ffe-8f87-70ac70eb1636 /mnt/steam2 ext4 defaults 0 2`

- **`/dev/sdb1`**: This is the device name of your external drive’s partition. Replace this with your actual device name.
- **`/mnt/external_drive`**: This is the mount point. Replace this with your chosen mount point.
- **`ext4`**: This is the filesystem type. Replace this with the correct filesystem type for your drive.
- **`defaults`**: This represents a set of default mount options. We will explore customizing these options later.
- **`0`**: This is the dump option, used for backup purposes. 0 indicates that this partition is not included in backups.
- **`2`**: This is the fsck option, specifying the order in which the filesystem is checked during boot. 2 signifies a medium priority for checking.
- `nofail`: Continues to boot/login even if the server is not reachable. Very important so you don't lock yourself out, which happened to me once.

## Unmounting

- Standard unmount: `sudo umount /mnt/remote_data`
- Force unmount if needed: `sudo fusermount -u /mnt/remote_data`
- Check if unmounted: `mount | grep sshfs`

[https://itsfoss.gitlab.io/post/how-to-mount-a-drive-permanently-in-linux-using-fstab-a-step-by-step-guide/](https://itsfoss.gitlab.io/post/how-to-mount-a-drive-permanently-in-linux-using-fstab-a-step-by-step-guide/)

[https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh](https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh)
