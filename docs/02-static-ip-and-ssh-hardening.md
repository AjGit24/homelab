# 02 Static IP and SSH Hardening

## What was done

- Set a static IP on the Pi using NetworkManager (`nmcli`)
- Generated an ed25519 SSH key pair on macOS and installed the public key on the Pi with `ssh-copy-id`
- Disabled SSH password authentication

## Static IP

The Rogers gateway admin login was not accessible, so a DHCP reservation was not an option. The address was set on the Pi itself instead.

```
sudo nmcli connection modify <wifi-connection-name> ipv4.addresses 10.0.0.141/24 ipv4.gateway 10.0.0.1 ipv4.dns "10.0.0.1 1.1.1.1" ipv4.method manual
sudo nmcli connection down <wifi-connection-name> && sudo nmcli connection up <wifi-connection-name>
```

Verified with `ip route | grep default`, which changed from `proto dhcp` to `proto static`. The address held after a reboot and after a full power cycle.

## SSH key authentication

```
ssh-keygen -t ed25519 -C "homelab-key" -f ~/.ssh/id_ed25519
ssh-copy-id <user>@homelab.local
```

## Disabling password authentication

Set `PasswordAuthentication no` in `/etc/ssh/sshd_config` and in `/etc/ssh/sshd_config.d/50-cloud-init.conf`. Validated with `sudo sshd -t`, restarted with `sudo systemctl restart ssh`.

Verified two ways:
- A normal login uses the key with no prompt
- `ssh -o PubkeyAuthentication=no <user>@homelab.local` is rejected with `Permission denied (publickey)`

## Issues hit

- **Editing `dhcpcd.conf` had no effect.** Current Raspberry Pi OS uses NetworkManager, not dhcpcd. `ip route` still showed `proto dhcp` after the edit. Checking `systemctl status NetworkManager` confirmed the cause, and the static IP was set with `nmcli` instead.
- **cloud-init overrode the SSH setting.** The main `sshd_config` includes files from `sshd_config.d/`, and `50-cloud-init.conf` set `PasswordAuthentication yes`. Both files had to be changed.
- **The key had an unintended passphrase.** The first `ssh-keygen` attempt did not save a key, and the second prompted for a passphrase on every login. It was removed with `ssh-keygen -p -f ~/.ssh/id_ed25519`.

## Next step

Install Pi-hole for network-wide DNS filtering.
