# Headless Ubuntu Server With Secure Remote Access: Off-Site Backup Node

**Daniel Fernandez** · Aspiring Systems Administrator · [dferntech.com](https://dferntech.com) · [dfernandez.tech@gmail.com](mailto:dfernandez.tech@gmail.com) · [github.com/dfernandez1185](https://github.com/dfernandez1185)

**Project type:** Personal project (home lab) · **Date:** November 2026 · **Role:** Sole administrator: planning, install, troubleshooting, documentation · **Status:** Running · backup jobs next

| | |
|---|---|
| **Objective** | Turn a retired laptop into an always-on Linux server for off-site backups and lab practice, reachable securely from anywhere. |
| **Outcome** | Ubuntu Server installed and updated, Wi-Fi fixed at the netplan level, and remote SSH working over Tailscale with no inbound ports opened. |
| **Skills** | Linux server install · LVM · netplan / systemd-networkd · log analysis (journalctl) · SSH · WireGuard mesh VPN · documentation |

## Background
My home lab spans two locations: the main server will live at my parents' house, and I wanted a second machine at my own home as an off-site backup, following the 3-2-1 backup rule. My old HP ENVY x360 had a broken hinge but working internals, so I repurposed it as a headless Ubuntu server. It connects over Wi-Fi only, so I needed secure remote access without changing the router.

## Requirements
- Headless Linux server, administered entirely over SSH
- Connects over Wi-Fi and reconnects on its own after a reboot
- Reachable securely from anywhere, with no ports opened on the home router
- Storage that can be resized later (LVM)
- No personal data left behind from the laptop's previous Windows install

## Environment
| Component | Detail |
|---|---|
| Hardware | HP ENVY x360 15 (2017): Intel Core i7-7500U, 12GB RAM, 512GB Toshiba SSD; broken hinge, so it runs closed as a server |
| Operating system | Ubuntu Server 26.04.1 LTS (headless, no desktop), Linux kernel 7.0 |
| Hostname / role | envy7-backup: off-site backup node and practice lab at my home |
| Network | Home Wi-Fi only (no Ethernet run), DHCP address; no port forwarding needed |
| Remote access | OpenSSH server + Tailscale 1.104 (WireGuard mesh VPN) |
| Install media | Rufus 4.16 on a 32GB USB drive (GPT, UEFI non-CSM, FAT32) |

## Troubleshooting log
| Symptom | Cause | Resolution |
|---|---|---|
| Wi-Fi adapter wlp4s0 stuck DOWN after first boot | Installer wrote a netplan config that matched the adapter by MAC address; netplan's networkd backend only supports Wi-Fi by interface name | Rewrote /etc/netplan to define wlp4s0 by name (removed match: and set-name:), ran sudo netplan apply |
| Needed proof the Wi-Fi actually authenticated | ip a alone doesn't show why a link is up or down | Read the WPA supplicant log with journalctl -u netplan-wpa-wlp4s0.service and confirmed CTRL-EVENT-CONNECTED |
| Kernel updates waiting after apt upgrade | Running kernel older than the installed one | Rebooted into the new kernel, then confirmed Wi-Fi reconnected on its own |

## Tools
| Item | Purpose |
|---|---|
| Rufus 4.16 | Write the Ubuntu ISO to USB (GPT / UEFI) |
| Ubuntu Server installer (Subiquity) | Storage, user and SSH setup |
| netplan, ip, journalctl, ping | Network configuration and troubleshooting |
| Tailscale | Encrypted remote access (WireGuard) |

## Safety & data handling
- Moved my files (music library, Steam account) off the laptop before wiping it.
- No ports opened on the router: remote access runs only through Tailscale's encrypted mesh, tied to my account.
- Blurred the Wi-Fi network name and password, MAC and IP addresses, disk serial, and account emails in all published photos.

## Procedure
1. **Backed up** personal files from the old Windows install before wiping the laptop.
2. **Created the installer USB** with Rufus, using GPT and UEFI (non-CSM) (Fig. 1).
3. **Booted the installer** from the laptop's UEFI boot menu (Fig. 2).
4. **Installed Ubuntu Server** on the whole SSD as an LVM group, created the admin account, and enabled OpenSSH (Fig. 3–4).
5. **Diagnosed the Wi-Fi failure:** wlp4s0 was down and netplan rejected its config (Fig. 5).
6. **Fixed the netplan config** by naming the interface directly, then verified the link, address and internet access (Fig. 6).
7. **Updated the system** with apt and rebooted into the new kernel.
8. **Installed Tailscale** and confirmed both my laptop and the server appear as connected machines (Fig. 7–8).

<table>
<tr><td align="center" valign="top"><img src="images/01-02-rufus--gpt-partition-scheme--uefi--non-c.jpg" height="170"><br><sub>Fig. 1 - Rufus settings</sub></td><td align="center" valign="top"><img src="images/02-01-uefi-boot-menu--booting-from-the-usb-dri.jpg" height="170"><br><sub>Fig. 2 - UEFI boot menu</sub></td></tr>
<tr><td align="center" valign="top"><img src="images/03-01-guided-storage--entire-disk-as-an-lvm-gr.jpg" height="170"><br><sub>Fig. 3 - LVM storage layout</sub></td><td align="center" valign="top"><img src="images/03-02-openssh-server-enabled-during-install.jpg" height="170"><br><sub>Fig. 4 - OpenSSH enabled</sub></td></tr>
<tr><td align="center" valign="top"><img src="images/04-01-netplan-apply-error-caused-by-the-match.jpg" height="170"><br><sub>Fig. 5 - netplan error</sub></td><td align="center" valign="top"><img src="images/04-02-after-the-fix--interface-up-with-an-addr.jpg" height="170"><br><sub>Fig. 6 - Fixed: link up, 0% loss</sub></td></tr>
<tr><td align="center" valign="top"><img src="images/05-01-tailscale-installed-from-its-official-pa.jpg" height="170"><br><sub>Fig. 7 - Tailscale installed</sub></td><td align="center" valign="top"><img src="images/05-02-tailscale-admin-console--server-and-lapt.jpg" height="170"><br><sub>Fig. 8 - Both machines connected</sub></td></tr>
</table>

Full step-by-step photo log: [docs/photo-log.md](docs/photo-log.md)

## Verification & results
| Test | Method | Result | Status |
|---|---|---|---|
| Wi-Fi link | ip a show wlp4s0 | State UP with a DHCP IPv4 address | Pass |
| Authentication | journalctl (WPA supplicant) | CTRL-EVENT-CONNECTED | Pass |
| Internet access | ping -c 3 1.1.1.1 | 3/3 replies, 0% loss, 11.1 ms average | Pass |
| Survives reboot | Reboot, then ip a | Reconnects to Wi-Fi on its own | Pass |
| Remote access | Tailscale console + SSH | Server shows Connected; SSH works from my laptop | Pass |
| Backups | Scheduled job | Not set up yet | Pending |

## Design decisions
- **Ubuntu Server LTS instead of a desktop OS.** No graphical desktop means less memory use, fewer packages to patch, and five years of security updates.
- **Tailscale instead of port forwarding.** Opening SSH to the internet invites brute-force attacks. Tailscale gives encrypted access only to my own signed-in devices, with no open inbound ports.
- **LVM storage.** Logical volumes can be grown or snapshotted later without repartitioning the disk.
- **Reading logs instead of guessing.** journalctl showed exactly whether the Wi-Fi authenticated, which separated a config problem from a password or signal problem.

## Lessons learned
- netplan has two backends: networkd (servers) and NetworkManager (desktops). They don't support the same options, so a valid-looking config can still fail.
- Error messages often name the fix: “only by interface name” pointed straight to removing the match: block.
- A mesh VPN like Tailscale solves remote access on networks where you can't (or shouldn't) open ports.

## Next steps
- [ ] Schedule automated backups from the main server (rsync or restic over Tailscale)
- [ ] Switch SSH to key-based login and disable password authentication
- [ ] Turn on unattended security updates
- [ ] Add a Samba share for files and music

## Skills & certification objectives
| Exam | Objectives practiced |
|---|---|
| CompTIA A+ Core 2 (220-1202) | 1.0 Operating Systems: Linux install and commands · 3.0 Software Troubleshooting |
| CompTIA Network+ | Network troubleshooting: interface state, IP addressing, connectivity testing; VPN concepts |
| CompTIA Security+ | Secure remote access, reducing attack surface (no open ports), data handling before reuse |

---
*Documentation: [PDF version](docs/homelab-ubuntu-server.pdf) · Last updated December 2026*
