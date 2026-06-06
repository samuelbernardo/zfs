# ZFS Pool & SSD Health Monitoring Plugins for Nagios

This repository contains two lightweight, production-grade bash plugins designed for Nagios Core or NRPE agents. These probes are highly recommended for non-redundant or striped storage configurations (such as striped ZFS Special Metadata VDEVs) where early hardware warning indicators are critical to avoiding pool faults.

## Features

1. **`check_zfs_errors`**: Parses active ZFS pools and flags anomalous block counters. It triggers a **CRITICAL** state if any virtual device (HDD, SSD, NVMe, or Log) encounters a non-zero `READ`, `WRITE`, or `CKSUM` error.
2. **`check_disk_wear`**: A unified health checker that pulls raw wear metrics from mixed flash controllers. It queries **NVMe** metrics via "Percentage Used" and parses **SATA SSD** SMART raw logs (Attributes 177/233) to verify percentage life consumed.
   * **WARNING Threshold**: $\ge$ 80% wear leveling consumed
   * **CRITICAL Threshold**: $\ge$ 90% wear leveling consumed

---

## System Requirements

* Linux Engine with `bash` shell capabilities.
* ZFS on Linux (`zfsutils-linux`).
* SMART Monitoring Tools Utility (`smartmontools` / `smartctl`).

On Debian/Ubuntu systems, missing packages can be initialized via:
```bash
sudo apt update && sudo apt install smartmontools zfsutils-linux -y
```

---

## Installation & Deployment

### 1. Copy Plugins to Nagios Directory
Place both plugin files into your target system's local Nagios plugin repository (typically `/usr/lib/nagios/plugins/`):

```bash
sudo cp check_zfs_errors /usr/lib/nagios/plugins/
sudo cp check_disk_wear /usr/lib/nagios/plugins/

# Enforce strict executable permissions
sudo chmod +x /usr/lib/nagios/plugins/check_zfs_errors
sudo chmod +x /usr/lib/nagios/plugins/check_disk_wear
```

### 2. Configure Sudoers Escalation
Both `zpool` and `smartctl` require root privileges to query system components. To allow the isolated `nagios` system profile to trigger these binaries securely without a password prompt, inject a dedicated rule block:

```bash
echo "nagios ALL=(ALL) NOPASSWD: /usr/sbin/zpool status *, /usr/sbin/smartctl *" | sudo tee /etc/sudoers.d/nagios
sudo chmod 0440 /etc/sudoers.d/nagios
```

*Note: Ensure that the script interior calls use the explicit `sudo` path wrapper (e.g., `sudo /usr/sbin/zpool status`) if running in tight local container boundaries.*

---

## Integration Setup

### NRPE Client Configuration (`/etc/nagios/nrpe.cfg`)
If monitoring this node remotely over an NRPE agent framework, add the following macro assignments to your service loop file:

```nagios
command[check_zfs_errors]=/usr/lib/nagios/plugins/check_zfs_errors
command[check_disk_wear]=/usr/lib/nagios/plugins/check_disk_wear
```

Restart your daemon endpoint to load changes:
```bash
sudo systemctl restart nagios-nrpe-server
```

### Nagios Server Object Definitions
Map the service architecture inside your central Nagios directory (e.g., `/etc/nagios3/conf.d/services.cfg`):

```nagios
define service {
    use                     generic-service
    host_name               your-storage-node
    service_description     ZFS Pool Storage Errors
    check_command           check_nrpe!check_zfs_errors
}

define service {
    use                     generic-service
    host_name               your-storage-node
    service_description     Flash Media Wear Indicators
    check_command           check_nrpe!check_disk_wear
}
```

---

## Verification and Manual Execution

You can run test passes manually by assuming the native `nagios` shell profile to confirm pathing and permissions work correctly:

```bash
# Test ZFS error script
sudo -u nagios /usr/lib/nagios/plugins/check_zfs_errors

# Expected Success Return:
# OK - All ZFS pool devices have 0 Read/Write/Checksum errors.

# Test SSD life cycle indicators
sudo -u nagios /usr/lib/nagios/plugins/check_disk_wear

# Expected Success Return:
# OK - All SSD life indicators healthy. Details: nvme0n1: 14% used; sda: 22% used; sdb: 41% used;
```

