# GPG Private Key Import Guide

Quick reference for restoring GPG private keys from encrypted backups and enabling Git commit signing.

## Prerequisites

- You can decrypt the backup (password, key file, or smartcard as applicable).
- `gpg` is installed and available in `$PATH`.

## Import a Private Key (Encrypted Backup)

```bash
# Decrypt and import in one step
gpg --decrypt ~/Downloads/backup_YYYY-MM-DD.sec.pgp | gpg --import

# Verify import (look for "sec" keys)
gpg --list-secret-keys --keyid-format=long
```

## Restore from Unencrypted Backup Files

```bash
# Import private keys
gpg --import ~/all-secret-keys.asc

# Restore trust database
gpg --import-ownertrust ~/ownertrust.txt
```

## Quick Troubleshooting

- **No secret keys shown**: the import failed or the backup is not a private key export.
- **Trust warnings**: restore ownertrust or set trust manually via `gpg --edit-key <KEY_ID>`.

## References
