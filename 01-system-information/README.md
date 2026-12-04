# 01 – System Information

## Objective

Collect and analyze hardware and operating system information from a Debian GNU/Linux 13 installation.

## 1. Operating System

Command:

```bash
cat /etc/os-release
```

Result:
- Distribution: Debian GNU/Linux
- Version: 13.8
- Codename: Trixie

## 2. Kernel Information

Command:

```bash
uname -r
```

Result:

`6.12.118+deb13-amd64`

## 3. Hardware Information

Command:

```bash
hostnamectl
```

Hardware:
- Manufacturer: Apple Inc.
- Model: MacBookPro11,1
- Architecture: x86-64

## 4. CPU Analysis

Command:

```bash
lscpu
```

Results:
- Intel Core i5-4278U
- 2 physical cores
- 4 logical processors
- Intel VT-x support

## 5. Memory Analysis

Command:

```bash
free -h
```

Results:
- Total RAM: 7.7 GiB
- Available RAM: 2.3 GiB
- Total Swap: 7.9 GiB

## 6. Storage Analysis

Command:

```bash
lsblk
```

| Device | Size | Purpose |
|---|---:|---|
| /dev/sda1 | 976 MB | EFI |
| /dev/sda2 | 224.9 GB | Root |
| /dev/sda3 | 7.9 GB | Swap |

## 7. Security Observations

The CPU vulnerability report identifies hardware-related security mitigations, including protections against Spectre and Meltdown.

Further analysis of Linux security mechanisms will be covered in later modules.

## 8. Conclusion

The system inventory provides a baseline for further Linux administration exercises.

**Status: Completed**
