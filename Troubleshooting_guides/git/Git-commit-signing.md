# Git Commit Signing

## TLDR

Quick steps to enable GPG-based commit signing in Git and VS Code.

1. Import your private GPG key into your keyring (GUI or CLI).
2. Get the key ID: `gpg --list-secret-keys --keyid-format LONG` (use the ID from the `sec` line).
3. Configure Git: `git config --global user.signingkey ABCD1234EF567890`.
4. Enable auto-signing: `git config --global commit.gpgsign true`.
5. Verify: `git log --show-signature` shows _"Good signature from..."_.

## Detailed Setup

```bash
# Set signing key (use your key ID from the "sec" line)
git config --global user.signingkey YOUR_KEY_ID

# Enable auto-signing
git config --global commit.gpgsign true
git config --global tag.gpgsign true

# Set email (must be verified on GitHub)
git config --global user.email "your@email.com"

# Optional: ensure Git uses gpg
git config --global gpg.program gpg
```

## Add Key to GitHub

```bash
# Export public key
gpg --armor --export YOUR_KEY_ID
```

Add to GitHub: [https://github.com/settings/keys](https://github.com/settings/keys) → "New GPG key".

**Important:** Email in key must be verified on GitHub.

## Re-sign Commits (if needed)

```bash
# Re-sign last 3 commits
git rebase --exec 'git commit --amend --no-edit -n -S' -i HEAD~3

# Force push
git push --force-with-lease
```

Command explanations:

- `git rebase`: start a rebase
- `-i`: interactive list of commits
- `HEAD~3`: last 3 commits
- `--exec 'git commit --amend --no-edit -n -S'`: after each commit, amend it without changing the message, skip hooks, and sign it.

Note: adjust `HEAD~3` to the number of commits you need to re-sign.

## Troubleshooting

### GitHub Rejects Signed Commits

Check verified emails:

```bash
curl -s https://api.github.com/users/YOUR_USERNAME/gpg_keys | \
  jq '.[] | select(.key_id == "YOUR_KEY_ID") | .emails'
```

Use a verified email in git config and re-sign commits.

### VS Code does not prompt for passphrase

Ensure a pinentry program is installed and `gpg-agent` is running. On Linux you may need `pinentry-tty` or `pinentry-gtk` depending on your setup.

### "gpg failed to sign the data"

- Confirm your key is available: `gpg --list-secret-keys --keyid-format LONG`.
- Ensure Git is using the right program: `git config --global gpg.program gpg`.
- Try a direct sign test: `echo test | gpg --clearsign`.

### Smartcard + Local Key

- `sec>` = Smartcard stub
- `sec` = Local key
- "card reference is overridden by key material" = Both present (normal)

GPG prefers smartcard when available, falls back to local key when removed.

## References

- [Signing commits - GitHub Docs](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits)

- [GitHub GPG Signature Verification](https://docs.github.com/en/authentication/managing-commit-signature-verification)

- [Git Signing Commits](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)
