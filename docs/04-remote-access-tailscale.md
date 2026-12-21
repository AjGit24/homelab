# 04: Remote access with Tailscale

## Goal

Reach the Pi from outside my home network without opening any ports. I can't log in to the Rogers gateway to configure port forwarding anyway, and exposing SSH to the internet is a risk I don't need.

## What I did

1. Created a free Tailscale account (Personal plan).
2. Installed Tailscale on the Pi using the official install script. I downloaded it and read it before running it. It added the Tailscale apt repository for Debian Trixie and installed version 1.106.6.
3. Ran `sudo tailscale up` and approved the login link in a browser.
4. Installed the Tailscale app on my Mac from the Mac App Store and signed in with the same account.
5. Both devices appeared on the Machines page of the admin console.

## Testing

- At home, `ssh ajaan_24@<pi tailscale ip>` logged in with my key and no password prompt.
- On a phone hotspot (a different network), the same command also logged in. `tailscale status` showed the Mac as `direct`, meaning a peer-to-peer connection with no relay.

## What broke

**Pi-hole stopped filtering the Mac.** After Tailscale installed, `dig google.com | grep SERVER` showed `100.100.100.100` instead of the Pi. That is Tailscale's MagicDNS resolver. `dig doubleclick.net +short` returned real addresses instead of `0.0.0.0`. Querying the Pi directly with `dig @10.0.0.141 doubleclick.net +short` still returned `0.0.0.0`, so Pi-hole was fine and MagicDNS was forwarding somewhere else. Fix: set the Mac's DNS to the Pi again, flush the cache with `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`, then toggle Tailscale off and on so MagicDNS re-read the setting.

**No internet on the hotspot.** My Mac's DNS was hard-set to the Pi's home address (10.0.0.141), which doesn't exist on another network, so every name lookup failed. Fix: `networksetup -setdnsservers Wi-Fi empty`. SSH to the Tailscale IP worked regardless because it doesn't need DNS.

## Current state

- SSH is still key-only, and no ports are open on the gateway.
- My Mac's DNS is currently set to empty, so Pi-hole is not filtering it until the next step.

## Next

- Add the Pi as a global nameserver in the Tailscale admin console, so Pi-hole filters my Mac at home and away.
- Optionally advertise the home subnet from the Pi as a Tailscale subnet router.
