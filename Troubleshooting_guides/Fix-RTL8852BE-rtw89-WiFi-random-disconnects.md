# Fixing random WiFi disconnects with the Realtek RTL8852BE (rtw89 driver)

The onboard WiFi of the ASUS TUF Gaming B550M-PLUS WiFi II (an AzureWave module
with a **Realtek RTL8852BE** 802.11ax chip, driven by the in-kernel `rtw89`
driver) kept dropping the connection every few minutes — 43 disconnects in 24
hours, each followed by an automatic reconnect ~5 seconds later. Signal
strength was excellent (−50 dBm), so it was clearly not an RF problem.

This is a **well-known rtw89 power-management bug**: the combination of the
driver's power-save mode and PCIe ASPM puts the card into a sleep state the
firmware doesn't reliably come back from. The fix is to disable both via module
options.

## Symptoms / how to diagnose

Check the journal for the disconnect pattern:

```bash
journalctl --since "-24 hours" | grep -E 'Lost carrier|disconnect-info|timed out to flush'
```

The telltale signs (in this order, repeating):

```text
kernel: rtw89_8852be 0000:0a:00.0: timed out to flush pci txch: 0
kernel: rtw89_8852be 0000:0a:00.0: timed out to flush queues
iwd[...]: Received Deauthentication event, reason: 4, from_ap: false
systemd-networkd[...]: wlan0: Lost carrier
```

Key detail: **`from_ap: false`** — the *local* machine tears down the
connection (mac80211 beacon-loss monitor, reason 4 = "disassociated due to
inactivity"), not the access point. Combined with the `timed out to flush`
PCI errors this points squarely at the driver/firmware, not the router.

Confirm that no workarounds are active yet (all should read `N` on an
unpatched system):

```bash
cat /sys/module/rtw89_core/parameters/disable_ps_mode
cat /sys/module/rtw89_pci/parameters/disable_aspm_l1
cat /sys/module/rtw89_pci/parameters/disable_aspm_l1ss
cat /sys/module/rtw89_pci/parameters/disable_clkreq
```

## The fix: disable power save and ASPM for the card

Create a modprobe drop-in:

```bash
sudo tee /etc/modprobe.d/rtw89.conf <<'EOF'
options rtw89_core disable_ps_mode=y
options rtw89_pci disable_aspm_l1=y disable_aspm_l1ss=y disable_clkreq=y
EOF
```

Then either **reboot** (simplest, avoids the gotchas below) or reload the
driver stack live:

```bash
sudo modprobe -r rtw89_8852be rtw89_8852b_common rtw89_pci rtw89_core
sudo modprobe rtw89_8852be
```

Verify the options took effect (all four must now read `Y`):

```bash
grep -H . /sys/module/rtw89_core/parameters/disable_ps_mode \
          /sys/module/rtw89_pci/parameters/disable_aspm_l1*  \
          /sys/module/rtw89_pci/parameters/disable_clkreq
```

The trade-off is slightly higher idle power draw of the WiFi card — irrelevant
on a desktop, measurable but minor on a laptop. The change is fully
reversible: delete `/etc/modprobe.d/rtw89.conf` and reboot.

## Gotchas when reloading the modules live

- **`rtw89_8852b_common` holds `rtw89_core`.** Removing only
  `rtw89_8852be rtw89_8852b rtw89_pci rtw89_core` fails with
  `FATAL: Module rtw89_core is in use` because the `8852b_common` helper module
  is still loaded. Include it in the removal list (as shown above), or check
  `lsmod | grep rtw89` to see what's actually loaded.
- **The interface may come back as `wlan1` instead of `wlan0`** after a live
  reload (new device index). iwd reconnects fine either way, but anything
  matching on the interface name (systemd-networkd `.network` files, firewall
  rules, scripts) breaks. Rename it back without rebooting:

  ```bash
  sudo ip link set wlan1 down
  sudo ip link set wlan1 name wlan0
  sudo ip link set wlan0 up
  ```

  A reboot also restores the original name.

## Notes

- Affected setup: CachyOS (kernel 7.0.11-1-cachyos-bore), iwd +
  systemd-networkd, firmware `rtw89/rtw8852b_fw-1.bin` version 0.29.29.15,
  Fritzbox 7590 AX (WPA3-Personal, 5 GHz).
- The frequent `invalid HE capabilities for <bssid>` lines from iwd are a
  separate, harmless quirk (Fritzbox advertises HE capabilities iwd considers
  malformed) and not related to the disconnects.
- If disconnects ever return despite these options, the next escalation steps
  are a newer `linux-firmware` (Realtek firmware fixes land there regularly)
  and checking `lspci -vv` for the card's ASPM state.
