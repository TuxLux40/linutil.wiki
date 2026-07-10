# Fixing NVMe APST latency spikes (slow app launch, sustained iowait)

NVMe drives with aggressive Autonomous Power State Transitions (APST) enter
deep sleep states between IO bursts. On desktop systems this causes
multi-hundred-millisecond wake latencies that manifest as sluggish application
launches, ~1-second delays opening KDE Settings or Brave, and a persistent
15% iowait in `top` despite low actual disk throughput.

Affected hardware confirmed: **Kioxia BG5 (KPART512GBC2DVT)** — a budget OEM
NVMe common in pre-built and barebones systems. The symptom is distinct from
thermal throttling (temps were fine) and is unrelated to LUKS, Btrfs zstd
compression, or WiFi.

## Symptoms / how to diagnose

App launch times feel like HDD-era even though an NVMe is installed:

```bash
time systemsettings6 &  # should open in <300ms, instead takes ~1s
```

`top` shows sustained iowait despite the drive doing almost nothing:

```
%Cpu(s): 4.8 us, 3.0 sy, 0.0 ni, 74.8 id, 15.6 wa ...
```

Confirm actual disk IO is low (rules out a write storm):

```bash
# Measure NVMe sector activity over 2 seconds
cat /proc/diskstats | awk '$3=="nvme0n1"{print "writes:",$10}'
sleep 2
cat /proc/diskstats | awk '$3=="nvme0n1"{print "writes:",$10}'
```

If the write count barely moves, the iowait is coming from read latency on
APST wake cycles, not sustained IO.

Check runtime power management state:

```bash
cat /sys/block/nvme0n1/device/power/runtime_status
# "unsupported" = APST is handled internally by the NVMe driver, not kernel PM
```

Check current APST latency limit:

```bash
cat /sys/module/nvme_core/parameters/default_ps_max_latency_us
# Default is 5500 (5.5ms) — permits deep sleep states on budget drives
```

## The fix: disable NVMe APST via kernel parameter

Add `nvme_core.default_ps_max_latency_us=0` to the kernel cmdline. The value
`0` disables APST entirely — the drive stays in its active power state and
never sleeps between IO bursts.

### Limine (CachyOS default)

Edit `/etc/default/limine` (the source for `limine-entry-tool`):

```bash
sudo sed -i 's/quiet nowatchdog splash rw/quiet nowatchdog nvme_core.default_ps_max_latency_us=0 rw/' /etc/default/limine
sudo limine-entry-tool
```

Verify the param landed in the generated config:

```bash
sudo grep "nvme_core" /boot/limine.conf
```

### GRUB

```bash
sudo sed -i 's/GRUB_CMDLINE_LINUX_DEFAULT="/GRUB_CMDLINE_LINUX_DEFAULT="nvme_core.default_ps_max_latency_us=0 /' /etc/default/grub
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

### systemd-boot

Add `nvme_core.default_ps_max_latency_us=0` to the `options` line in your
loader entry (typically `/boot/loader/entries/*.conf`).

Reboot, then verify:

```bash
cat /sys/module/nvme_core/parameters/default_ps_max_latency_us
# Expected: 0
```

## Also fixed in the same pass: remove `splash`

On CachyOS with Limine, `splash` in the cmdline activates Plymouth, which
held the DRM lock on card1 during soft reboots — blocking gamescope from
acquiring the display. The sed command above removes it at the same time.

## Trade-offs

| | With APST | Without APST (this fix) |
|---|---|---|
| App launch latency | +200–800ms on cold reads | Baseline NVMe speed |
| iowait at idle | ~15% | <2% |
| Power consumption | Slightly lower at idle | Negligible increase on desktop |

The power difference is immeasurable on a desktop. On a laptop/portable
device, consider `nvme_core.default_ps_max_latency_us=5500` (kernel default)
to retain battery savings while still preventing the deepest sleep states.

## Notes

- Tested on CachyOS, kernel 7.0.12-1-cachyos-bore-lto, Limine 12.3.3
- Drive: Kioxia KPART512GBC2DVT (BG5 series) behind LUKS → Btrfs
- A faster Samsung PM981 (nvme1) was present but unused — installing the OS
  on the Samsung would be the permanent fix; this kernel param is the
  non-destructive workaround
- The linutil `fixes/nvme-apst-disable.sh` script automates this change
