# Photo log: Headless Ubuntu Server With Secure Remote Access: Off-Site Backup Node

Chronological record of the install. Network names, passwords, MAC and IP addresses, and account emails are blurred.

[← Back to the project summary](../README.md)

## Step 1: Creating the installer USB
I downloaded Ubuntu Server 26.04.1 LTS and wrote it to a 32GB USB drive with Rufus, using GPT and UEFI (non-CSM) to match the laptop's firmware.

<table>
<tr><td align="center" valign="top"><img src="../images/01-01-ubuntu-server-26-04-1-lts-download.jpg" height="160"><br><sub>Ubuntu Server 26.04.1 LTS download</sub></td><td align="center" valign="top"><img src="../images/01-02-rufus--gpt-partition-scheme--uefi--non-c.jpg" height="160"><br><sub>Rufus: GPT partition scheme, UEFI (non-CSM) target</sub></td></tr>
</table>

## Step 2: Booting the installer
I opened the laptop's one-time boot menu and chose the USB drive's UEFI entry.

<table>
<tr><td align="center" valign="top"><img src="../images/02-01-uefi-boot-menu--booting-from-the-usb-dri.jpg" height="160"><br><sub>UEFI boot menu: booting from the USB drive</sub></td></tr>
</table>

## Step 3: Installing Ubuntu Server
I used the whole internal SSD with LVM, so storage can be resized later, and enabled the OpenSSH server during install for remote administration.

<table>
<tr><td align="center" valign="top"><img src="../images/03-01-guided-storage--entire-disk-as-an-lvm-gr.jpg" height="160"><br><sub>Guided storage: entire disk as an LVM group (disk serial blurred)</sub></td></tr>
<tr><td align="center" valign="top"><img src="../images/03-02-openssh-server-enabled-during-install.jpg" height="160"><br><sub>OpenSSH server enabled during install</sub></td></tr>
</table>

## Step 4: Troubleshooting Wi-Fi
After the first boot, the Wi-Fi adapter stayed down. netplan refused to apply the installer's config because it identified the adapter with a match: block, which the networkd backend doesn't support for Wi-Fi. I rewrote the config to name the interface (wlp4s0) directly, re-applied it, checked the wpa_supplicant log, and confirmed connectivity.

<table>
<tr><td align="center" valign="top"><img src="../images/04-01-netplan-apply-error-caused-by-the-match.jpg" height="160"><br><sub>netplan apply error caused by the match: block (network details blurred)</sub></td></tr>
<tr><td align="center" valign="top"><img src="../images/04-02-after-the-fix--interface-up-with-an-addr.jpg" height="160"><br><sub>After the fix: interface UP with an address, 3/3 pings, 0% loss (addresses blurred)</sub></td></tr>
</table>

## Step 5: Secure remote access with Tailscale
I installed Tailscale, which builds an encrypted WireGuard mesh between my own devices, so I can SSH into the server from anywhere without opening any ports on the router.

<table>
<tr><td align="center" valign="top"><img src="../images/05-01-tailscale-installed-from-its-official-pa.jpg" height="160"><br><sub>Tailscale installed from its official package repository</sub></td></tr>
<tr><td align="center" valign="top"><img src="../images/05-02-tailscale-admin-console--server-and-lapt.jpg" height="160"><br><sub>Tailscale admin console: server and laptop both connected (emails and addresses blurred)</sub></td></tr>
</table>
