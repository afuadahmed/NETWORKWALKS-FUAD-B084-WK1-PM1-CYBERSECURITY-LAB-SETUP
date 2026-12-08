# Cybersecurity Lab Environment Setup | Week 1 (WK1-PM1)

**Networkwalks Cybersecurity Internship — Batch B084**  
**Intern:** Fuad Ahmed  
**Module:** WK1-PM1 — Practical Lab Environment Setup

## 1. Project overview

This project establishes a virtual cybersecurity laboratory on my Windows computer using VMware Workstation Pro and Kali Linux. The objective is to configure a private NAT network, assign a static IPv4 address, verify internet access, enable host–guest integration and preserve a baseline snapshot for future authorized lab exercises.

The project guide recommends VirtualBox and allows VMware as a fallback in special circumstances. I used my existing VMware installation and Kali Linux VM, adapting the networking configuration to VMware. Separate approval of this substitution has not been confirmed.

## 2. Lab configuration

| Component | Configuration |
| --- | --- |
| Host OS | Windows |
| Hypervisor | VMware Workstation Pro |
| Guest OS | Kali Linux |
| Virtual network | VMnet8 (NAT) |
| Subnet | `10.0.0.0/24` |
| Subnet mask | `255.255.255.0` |
| Kali IPv4 address | `10.0.0.2/24` |
| NAT gateway | `10.0.0.254` |
| Configured DNS servers | `8.8.8.8`, `1.1.1.1` |
| VMnet8 DHCP | Disabled |
| Host virtual adapter | Connected |
| Shared folder | Windows Downloads, accessible at `/mnt/hgfs/Downloads` |

```mermaid
flowchart TD
    Internet[Internet] --- Host[Windows host]
    Host --- NAT[VMnet8 NAT: 10.0.0.0/24]
    NAT --- Kali[Kali Linux: 10.0.0.2/24]
    Host -. Shared Downloads folder .- Kali
```

## 3. Implementation

### 3.1 Kali Linux virtual machine

I used an existing Kali Linux virtual machine in VMware Workstation and started it successfully.

![Kali Linux desktop](screenshots/01-kali-desktop.png)

### 3.2 VMware NAT network

Using the Virtual Network Editor, I configured VMnet8 as NAT, set the subnet to `10.0.0.0/24`, kept the host virtual adapter connected and disabled DHCP for the static-IP lab. I set the NAT gateway to `10.0.0.254` to avoid a conflict with the required Kali address, `10.0.0.2`.

![VMnet8 configuration](screenshots/02-nat-network.png)

![NAT gateway configuration](screenshots/03-nat-gateway.png)

### 3.3 Static IP configuration

I identified the NetworkManager connection profile and applied the static IPv4 settings:

```bash
nmcli connection show
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 10.0.0.2/24 \
  ipv4.gateway 10.0.0.254 \
  ipv4.dns "8.8.8.8 1.1.1.1"
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"
```

### 3.4 Network verification

```bash
ip -br a
ip route
ping -c 4 8.8.8.8
ping -c 4 google.com
```

| Test | Observed result |
| --- | --- |
| Kali IPv4 address | `eth0` — `10.0.0.2/24` |
| Default route | Via `10.0.0.254` |
| Public IP reachability | 4/4 replies; 0% packet loss |
| Domain name resolution and reachability | `google.com` resolved; 4/4 replies; 0% packet loss |
| Average round-trip time to 8.8.8.8 | 35.946 ms |
| Average round-trip time to google.com | 32.681 ms |

![Static IPv4, default route, internet and DNS verification](screenshots/04-network-verification.png)

### 3.5 Clipboard and drag-and-drop

Both **Enable drag and drop** and **Enable copy and paste** are checked under VMware VM Settings → Options → Guest Isolation. The screenshot documents the enabled settings; separate functional tests are not recorded here.

![Guest integration settings](screenshots/05-guest-isolation.png)

### 3.6 Shared folder configuration and test

I enabled the Windows Downloads shared folder in VMware VM Settings → Options → Shared Folders. The folder was visible in Kali and its contents could be listed from the terminal.

![Shared folder configuration](screenshots/06-shared-folder.png)

```bash
ls /mnt/hgfs/
ls /mnt/hgfs/Downloads
```

![Shared Downloads folder access](screenshots/07-shared-folder-test.png)

*Unrelated personal filenames have been redacted from this screenshot for privacy.*

### 3.7 Baseline snapshot

I created a VM snapshot named **WK1-PM1-Clean-Kali-Lab**. VMware Snapshot Manager confirms the snapshot was created on 8 December 2026. It provides a recovery point for later lab work; a restore test was not performed.

![Baseline snapshot in VMware Snapshot Manager](screenshots/08-snapshot.png)

*Personal filenames in the background and the snapshot preview have been redacted for privacy.*

## 4. Troubleshooting

- **Gateway conflict prevention:** VMware normally uses the second subnet address for its NAT gateway. Because the project requires that address for Kali Linux, I configured the gateway as `10.0.0.254` and verified the default route and connectivity.
- **Terminal input error:** An initial ping command contained unintended pasted characters after the domain name. I cleared the input and re-entered the correct command. The subsequent test resolved the domain and returned four successful replies with no packet loss.

## 5. Learning outcomes

This project strengthened my practical understanding of NAT networking, static IPv4 configuration, default routes, DNS resolution, virtualization settings, host–guest file sharing and VM snapshots. The collected evidence demonstrates a working Kali Linux environment with internet connectivity and a recovery snapshot.

The scope of this repository is the main WK1-PM1 project only. The optional Windows, Android and Wireshark projects are not included. Testing was confined to my own lab and ordinary public connectivity checks. For future vulnerable-machine or untrusted-file exercises, I will disable host folder sharing and clipboard integration when they are not required.

## 6. References

- Networkwalks, Week 1 Project Module 1 and Program Guide (provided internship materials).
- [Networkwalks Week 1 instructor video](https://www.youtube.com/watch?v=K6rMQdg10Zk)
- [Kali Linux VMware documentation](https://www.kali.org/docs/virtualization/)
