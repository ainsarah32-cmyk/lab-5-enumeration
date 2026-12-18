Below is a GitHub-ready `README.md`. Create a repository, add a file named `README.md`, and paste in the content inside the box.

> **Privacy note:** The report includes your full name and student ID. Consider making the repository private and inviting your lecturer as a collaborator.

```markdown
# Lab 5: Enumeration

**Student Name:** NUR AIN SARAH BINTI MOHAMMAD FADZIL  
**Student ID:** 52215125973  
**Target IP Address:** `192.168.56.101`

---

## 1. Objective

The objective of this lab was to perform network enumeration against a
Metasploitable 2 target. The exercises aimed to identify its operating system,
open ports, running services, software versions, user information, and
accessible network resources.

The findings were used to identify potential security weaknesses. No
exploitation was performed.

## 2. Lab Setup

| Machine | Purpose |
|---|---|
| Windows | Nmap, FTP, NetBIOS, and ping tests |
| Kali Linux | `enum4linux`, `showmount`, `rpcinfo`, Netcat, and additional Nmap scans |
| Metasploitable 2 | Target machine |

The target IP address was confirmed by running `ifconfig` on Metasploitable. The
`eth0` interface displayed the address **192.168.56.101**.

Connectivity was verified by pinging the target from Windows. All four packets
received replies, with **0% packet loss**.

## 3. Enumeration Activities and Findings

### Challenge 1: NetBIOS Enumeration

**Machine:** Windows  
**Target:** `192.168.56.101`  
**Command recorded:** `nbtstat -a 192.168.56.101`

#### Result

The Ethernet 2 host-only adapter returned a NetBIOS remote name table. The
“Host not found” messages shown for other adapters, such as Wi-Fi and Local
Area Connection, did not affect the successful query through the host-only
adapter.

The response disclosed:

- **Hostname:** `METASPLOITABLE`
- **Workgroup:** `WORKGROUP`
- A file-server service entry

This information was obtained without authentication. The workgroup name does
not indicate that the machine belongs to an Active Directory domain.

**Command note:** Windows documents `-A` for querying by IP address and `-a`
for querying by name. The documented IP-based form is
`nbtstat -A 192.168.56.101`. The command above is retained as originally
recorded.

---

### Challenge 2: Fast Nmap Scan

**Machine:** Windows  
**Target:** `192.168.56.101`  
**Command:** `nmap -F 192.168.56.101`

#### Result

The target was up, with a reported latency of **0.15 seconds**. The fast scan
checked 100 common ports and reported:

- **18 open ports**
- **82 closed ports**
- **Scan duration:** 8.26 seconds

The open ports included services associated with Telnet, NFS, VNC, and legacy
r-services. The number of exposed services represents a large attack surface,
particularly where services are outdated or use unencrypted communication.

The MAC address reported by Nmap matched the address shown by `ifconfig`,
supporting the identification of the target.

---

### Challenge 5: TTL OS Fingerprinting

**Machine:** Windows  
**Target:** `192.168.56.101`  
**Command:** `ping 192.168.56.101`

#### Result

Four packets were sent and four replies were received, resulting in **0% packet
loss**. The average round-trip time was **20 ms**, and every reply showed
`TTL=64`.

A TTL of 64 is consistent with many Linux and Unix systems. This agrees with the
target being an Ubuntu-based Metasploitable 2 machine. However, TTL alone cannot
reliably identify an operating system because TTL values can vary between
systems and may decrease as packets pass through routers.

This was an **active fingerprinting** test because ping requests were sent to
the target.

---

### Challenge 7: SMTP VRFY

**Machine:** Kali Linux  
**Target:** `192.168.56.101`, port `25`  
**Commands:** Connect using `nc 192.168.56.101 25`, then enter:

    VRFY root
    VRFY msfadmin
    VRFY fakeuser123

#### Result

The SMTP server returned different responses for the tested usernames:

| Username | Response |
|---|---|
| `root` | `252` |
| `msfadmin` | `252` |
| `fakeuser123` | `550` |

The server banner also disclosed **Postfix on Ubuntu**.

The different responses could help an attacker distinguish possible usernames.
However, SMTP response `252` means the server cannot verify the user but will
accept a message and attempt delivery. It does **not**, by itself, confirm that
the username exists.

**Mitigation:** Disable the SMTP `VRFY` command where it is not required. In
Postfix, this can be configured with:

    disable_vrfy_command = yes

Server responses should also be reviewed for other ways they may disclose
usernames.

---

### Challenge 9: FTP Banner

**Machine:** Windows  
**Target:** `192.168.56.101`, port `21`  
**Command:** `nmap -sV -p21 192.168.56.101`

#### Result

Nmap reported that `21/tcp` was open and identified the service as
**vsftpd 2.3.4**. Its service information indicated a Unix operating system.
The FTP connection in Challenge 10 also displayed the banner:

    220 (vsFTPd 2.3.4)

A compromised distribution of vsftpd 2.3.4 is associated with a backdoor
identified as **CVE-2011-2523**. The version banner is therefore a significant
finding, although the banner alone does not prove that this particular
installation contains the backdoor.

Only enumeration was performed; the backdoor was not exploited.

**Mitigation:** Replace outdated software with a supported version obtained
from a trusted source, and restrict FTP access where it is not required.

---

### Challenge 10: Anonymous FTP Login

**Machine:** Windows  
**Target:** `192.168.56.101`, port `21`  
**Procedure:** Connect using `ftp 192.168.56.101`, enter the username
`anonymous` and a password, then run `dir`.

#### Result

The server permitted anonymous login and returned response code `230`. The
directory listing did not show any readable files.

Anonymous FTP allows network users to access resources made available to the
anonymous account. Although no files were found during this test, files added
later could be exposed if the same access settings remain in place. The test
did not demonstrate access beyond the FTP account.

**Mitigation:** Disable anonymous FTP if it is unnecessary. If it is required,
restrict the shared directory, account permissions, and network access.

---

### Challenge 12: Enum4linux

**Machine:** Kali Linux  
**Target:** `192.168.56.101`  
**Command:** `enum4linux -a 192.168.56.101`

#### Result

Enum4linux connected using an empty username and password, known as a
**null session**. It enumerated users and groups through RID cycling. The
reported domain SID was:

    S-1-5-21-1042354039-2475377354-766472396

No printers were returned.

The null session allowed account and group information to be obtained without
authentication. The “Domain” labels reflect Windows-style naming used by
Samba; they do not, by themselves, establish that the machine belongs to an
Active Directory domain. Disclosed usernames could assist password-guessing
attempts against other services.

**Mitigation:** Restrict anonymous Samba access and enumeration in `smb.conf`,
and limit SMB access to authorized hosts.

---

### Challenge 13: NFS Exports

**Machine:** Kali Linux  
**Target:** `192.168.56.101`  
**Command:** `showmount -e 192.168.56.101`

#### Result

The command returned:

    Export list for 192.168.56.101:
    / *

The root directory `/` was listed as exported to all hosts. This is a serious
misconfiguration because it potentially exposes sensitive filesystem content
to network clients.

However, `showmount` alone does not establish which files can actually be read
or written. Access depends on the export options, file permissions, and other
controls. The export also does not necessarily include every separately
mounted filesystem.

The result is consistent with the NFS-related ports `111` and `2049` observed
in Challenge 2.

**Mitigation:** Export only required directories to authorized hosts, use
read-only access where possible, and enable `root_squash`. Remove the export
if it is not required.

---

### Challenge 16: Version Detection

**Machine:** Kali Linux  
**Target:** `192.168.56.101`  
