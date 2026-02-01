# Borg Backup - Mount NAS Repository

## Mount Backup

```bash
# Create mount point
mkdir -p /mnt/backup

# Mount the repository
borg mount /path/to/borg/repository /mnt/backup

# Or mount specific archive:
borg mount /path/to/borg/repository::archive-name /mnt/backup
```

## Unmount

```bash
borg umount /mnt/backup
```

## List Archives

```bash
borg list /path/to/borg/repository
```

## With Password

```bash
BORG_PASSPHRASE='your-password' borg mount /path/to/borg/repository /mnt/backup
```
