# 03 Pi-hole

## What was done

- Installed Pi-hole v6 on the Pi with the official installer (Raspberry Pi OS Lite, Debian 13 Trixie)
- Used Cloudflare as the upstream DNS provider and the default StevenBlack blocklist (about 92,000 domains)
- Pointed the Mac's DNS at the Pi-hole to test it

## Install

```
wget -O basic-install.sh https://install.pi-hole.net
less basic-install.sh
sudo bash basic-install.sh
```

The script was downloaded and read before running. Installer choices: interface `wlan0`, upstream Cloudflare (DNSSEC), default blocklist, query logging on, privacy mode "Show everything".

## Testing

Asked the Pi-hole directly, without changing any settings:

```
dig @10.0.0.141 google.com +short
dig @10.0.0.141 doubleclick.net +short
```

The first returned real addresses and the second returned `0.0.0.0`, which is how Pi-hole answers for a blocked domain.

Then set the Mac to use it and confirmed with `dig google.com | grep SERVER`:

```
networksetup -setdnsservers Wi-Fi 10.0.0.141
networksetup -setdnsservers Wi-Fi empty
```

The second command reverts the change. After a few minutes of browsing, the dashboard showed 741 queries with 152 blocked (20.5%), from two clients: the Mac and the Pi itself.

## Issues and findings

- The installer preselected `eth0`. The Pi is on Wi-Fi, so `wlan0` had to be selected manually. Otherwise Pi-hole would listen on an interface with no connection.
- A forum thread reported a dependency package error when installing on Trixie. It did not occur here.
- `mask.icloud.com`, the iCloud Private Relay endpoint, appeared in the top blocked domains. Apple documents blocking it as the way for a network to signal that Private Relay is unavailable, and the user is alerted to disable it for that network. Pi-hole has a setting for this behavior (`BLOCK_ICLOUD_PR`).
- Only the Mac uses the Pi-hole. The Rogers gateway admin login is locked, so DNS cannot be changed for the whole network yet. OPNsense is planned to take over DHCP and DNS in phase 4.
- The Pi is now a single point of failure for any device that uses it. With the Pi off, the Mac cannot resolve names until its DNS setting is reverted.

## Next step

Remote access to the home network, using Tailscale first and WireGuard later.
