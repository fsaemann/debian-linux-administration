# 02 – User & Group Management

## Objective

Analyze Linux user accounts, group memberships and administrative privileges on a Debian GNU/Linux 13 system.

## 1. Current User

**Command:**
```bash
whoami
```

**Result:**
- Current user: `hackhunt`

## 2. User ID and Group Memberships

**Command:**
```bash
id
```

**Result:**
- UID: 1000
- Primary GID: 1000
- Primary group: hackhunt
- Supplementary groups: sudo, wireshark, nordvpn, netdev, plugdev, lpadmin, scanner and additional system groups.
- Default shell: ZSH (`/usr/bin/zsh`)

## 3. System User Accounts

**Command:**
```bash
getent passwd
```

**Findings:**

The system contains regular user accounts and service accounts.

Examples:
- root – System administrator
- www-data – Web server service account
- debian-tor – Tor service account
- messagebus – System communication
- Debian-gdm – Display manager

Many service accounts use `/usr/sbin/nologin` or `/bin/false` to prevent interactive login.

## 4. Group Management

**Command:**
```bash
getent group
```

**Findings:**

The user `hackhunt` belongs to several groups providing access to system devices and services.

Relevant groups:
- sudo – Administrative privileges
- wireshark – Network packet analysis
- netdev – Network device access
- nordvpn – VPN functionality
- lpadmin – Printer administration

## 5. Sudo Privileges

**Command:**
```bash
sudo -l
```

**Result:**

The user `hackhunt` has unrestricted sudo privileges:

`(ALL : ALL) ALL`

This allows administrative commands to be executed with elevated privileges.

## Security Observations

- UID 1000 identifies the regular user account.
- Service accounts use restricted login shells.
- Administrative privileges are assigned through the sudo group.
- Excessive privileges increase the impact of a compromised account.
- The principle of least privilege is an important security practice.

## Conclusion

This exercise provided practical experience in Linux user management, group memberships, system accounts and privilege inspection.

**Environment:** Debian GNU/Linux 13 (Trixie)

**Status:** Completed
