# 01 — Initial Setup: Flash, Boot, SSH Access

## What was done

- Flashed Raspberry Pi OS Lite (64-bit) to a 32GB microSD card using Raspberry Pi Imager on macOS
- Used Imager's OS customization (headless setup) to pre-configure: hostname, username/password, Wi-Fi credentials, and SSH (password auth enabled)
- Booted the Pi with no monitor or keyboard attached

## Result

- Pi joined the home Wi-Fi network and was reachable via mDNS at `homelab.local`
- SSH access confirmed from macOS: `ssh username@homelab.local`
- Verified internet connectivity from the Pi with `ping google.com`

## Notes / issues hit

- First attempt to `ping homelab.local` immediately after power-on failed to resolve. This was simply because the Pi hadn't finished booting yet — first boot over Wi-Fi takes longer than expected (filesystem expansion + first-time config), around 2-3 minutes. Waiting resolved it.

## Next step

Set a static IP and switch from password-based to key-based SSH authentication.
