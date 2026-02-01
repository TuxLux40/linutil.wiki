# How to set up VS Code without Docker on Synology NAS

## Install Homebrew

Use this script to install homebrew: [https://github.com/MrCee/Synology-Homebrew](https://github.com/MrCee/Synology-Homebrew)

## Enable TCP forwarding in SSH config

Edit the SSH config file: `sudo micro /etc/ssh/sshd_config` and enable `AllowTcpForwarding` in line 88.

## Why not Docker?

I found this easier to setup than a container and more importantly it is more leightweight than a slow, laggy webUI. Also it now has access to the entire filesystem, which makes ideal for AI agents to work with.
