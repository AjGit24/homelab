# Homelab

A home network and self-hosting lab built on a Raspberry Pi 4, documenting the process as I learn networking and sysadmin fundamentals from the ground up.

## Goal

Build a small, functional home network step by step, starting with a single headless server and working toward VLAN segmentation, a self-hosted VPN, containerized services, and monitoring. Each stage is documented in `/docs` as it's completed, including what broke and how it was fixed.

## Hardware

- Raspberry Pi 4 Model B
- 32GB microSD card

## Progress

- [x] Flash Raspberry Pi OS Lite (64-bit), headless boot, SSH access — see [`docs/01-initial-setup.md`](docs/01-initial-setup.md)
- [x] Static IP + SSH key-based hardening, see [`docs/02-static-ip-and-ssh-hardening.md`](docs/02-static-ip-and-ssh-hardening.md)
- [x] Pi-hole DNS filtering (Mac only for now), see [`docs/03-pi-hole.md`](docs/03-pi-hole.md)
- [x] Remote access with Tailscale, see [`docs/04-remote-access-tailscale.md`](docs/04-remote-access-tailscale.md)
- [ ] WireGuard VPN
- [ ] Docker + reverse proxy (Nginx/Caddy) with HTTPS
- [ ] VLAN segmentation with a managed switch
- [ ] Monitoring dashboard (Uptime Kuma / Grafana)

## Documentation

Each milestone gets its own write-up in `/docs`, covering the setup steps, decisions made, and any issues hit along the way.
