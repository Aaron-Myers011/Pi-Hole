<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://pi-hole.github.io/graphics/Vortex/Vortex_Vertical_wordmark_darkmode.png">
    <source media="(prefers-color-scheme: light)" srcset="https://pi-hole.github.io/graphics/Vortex/Vortex_Vertical_wordmark_lightmode.png">
    <img src="https://pi-hole.github.io/graphics/Vortex/Vortex_Vertical_wordmark_lightmode.png" width="168" height="270" alt="Pi-hole logo">
  </picture>
</p>
<p align="center">
  Pi-hole® is a DNS sinkhole that protects your devices from unwanted content without installing any client-side software.<br>
  <a href="https://pi-hole.net/">https://pi-hole.net/</a>
</p>

# Pi-hole Installation and Configuration

This tutorial outlines the installation and configuration of [Pi-hole](https://pi-hole.net/) on a Raspberry Pi 4B. The original 2024 guide covered a basic install and extra block lists. This update covers the same foundation on **Pi-hole v6**, then adds [Unbound](https://docs.pi-hole.net/guides/dns/unbound/) as a private recursive DNS resolver, [HaGeZi's](https://github.com/hagezi/dns-blocklists) Multi Pro list, and [Tailscale](https://tailscale.com/docs/solutions/block-ads-all-devices-anywhere-using-raspberry-pi) so phones and laptops can keep using the Pi-hole away from home. A subnet router on the Pi can also reach other devices on the LAN that do not run Tailscale.

Commands and settings below follow the official Pi-hole and Tailscale documentation. Replace placeholders such as `<pi-ip>` and `<your-LAN-subnet>` with values from your own network.

## Overview

To set up Pi-hole on your network, you will need to do the following:

1. Install Raspberry Pi OS Lite (64-bit) onto a Raspberry Pi 4B.
2. Enable SSH with key-only login, then update the OS.
3. Install Pi-hole and set a web interface password.
4. (Optional but recommended) Add stronger block lists and update Gravity.
5. Point DNS on your network, and later on your tailnet, at the Raspberry Pi.
6. (Recommended) Install Unbound and use it as Pi-hole's only upstream resolver.
7. (Optional) Install Tailscale for ad blocking away from home, and advertise your LAN as a subnet route if you want remote access to local devices.

## Hardware and operating system

- **Hardware:** Raspberry Pi 4B, a suitable official power supply, and a microSD card (plus an adapter to write the card from another computer).
- **Operating system:** Raspberry Pi OS Lite 64-bit (Debian 13 based), running headless. There is no desktop session on this install; all setup is done over SSH from another computer.
- **Network:** Give the Pi a reserved or static IPv4 address on your LAN so clients always know where DNS lives. This guide uses `<pi-ip>` as a placeholder for that address. Reserve it in your router's DHCP settings, or set it on the Pi itself.

## List of needed items

- Raspberry Pi 4B
- Suitable power supply
- MicroSD card
- Adapter to connect the microSD card to your usual computer
- Another computer, used to write the OS image and to SSH in after first boot

## Raspberry Pi OS install

Go to [https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/) and download Raspberry Pi Imager.

<p>
<img src="https://i.imgur.com/izQxZGU.png" height="80%" width="80%" alt="Raspberry Pi Imager download page">
</p>

Once it is downloaded and installed, choose the Raspberry Pi 4 and select **Raspberry Pi OS Lite (64-bit)**. In OS Customisation, set a username and hostname of your choosing, configure Wi-Fi only if the Pi will not use Ethernet, enable SSH, and choose public-key authentication. Paste your public key there so the first boot already accepts key-based SSH. Prefer "public-key authentication only" / "allow public-key authentication only" if Imager offers that option, so password logins are not enabled in the first place.

<p>
<img src="https://i.imgur.com/Gg957DH.png" height="80%" width="80%" alt="Raspberry Pi Imager, choosing the OS image">
</p>

Write the image to the microSD card.

<p>
<img src="https://i.imgur.com/uXzaySp.png" height="80%" width="80%" alt="Raspberry Pi Imager writing the OS image to the microSD card">
</p>

When it finishes, eject the card and insert it into the Raspberry Pi, then power the Pi on.

## SSH key-only login

Because this is a headless host, SSH is the way in. Key-only login is strongly recommended: a private key on your computer proves who you are, and a guessed or leaked password is not enough to log in.

If you enabled SSH keys in Imager but password authentication is still allowed, disable it after you have confirmed that key-based login works. Create a drop-in file such as `/etc/ssh/sshd_config.d/disable-password-auth.conf` with:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
```

Then reload SSH:

```bash
sudo systemctl reload ssh
```

Keep a working key-based session open until you have tested a second login. Do not disable password authentication until key login is working, or you can lock yourself out.

## Raspberry Pi update

Once the device is set up and powered on, open a terminal and SSH in from your other computer.

<p>
<img src="https://i.imgur.com/niIvCQz.png" height="80%" width="80%" alt="Terminal session on the Raspberry Pi">
</p>

Copy and run the following command:

```bash
sudo apt update && sudo apt upgrade
```

<p>
<img src="https://i.imgur.com/It3UMoq.png" height="80%" width="80%" alt="Running apt update and apt upgrade">
</p>

Once complete, reboot the Raspberry Pi:

```bash
sudo reboot now
```

<p>
<img src="https://i.imgur.com/ZSUWGAd.png" height="80%" width="80%" alt="Rebooting the Raspberry Pi after system updates">
</p>

## Pi-hole installation

Once the Pi has rebooted, copy and run the following command:

```bash
curl -sSL https://install.pi-hole.net | bash
```

It is good practice to open [https://install.pi-hole.net](https://install.pi-hole.net) in a browser first and review the script before piping it to `bash`.

<p>
<img src="https://i.imgur.com/YdxDnIm.png" height="80%" width="80%" alt="Starting the official Pi-hole installer">
</p>

Follow the installer prompts.

<p>
<img src="https://i.imgur.com/gU8nj6n.png" height="80%" width="80%" alt="Pi-hole installer welcome screen">
</p>

When you are picking your upstream DNS provider, you can select Quad9, a non-profit organization that operates a privacy- and security-focused public DNS service. Their site is [https://quad9.net/](https://quad9.net/). This is a solid choice for the initial install. Later in this guide, Unbound will replace that upstream so the Pi resolves DNS itself.

Continue the installation and choose your own logging preference.

<p>
<img src="https://i.imgur.com/Kd7W5qy.png" height="80%" width="80%" alt="Choosing Quad9 as the upstream DNS provider in the installer">
</p>

Take note of the IP address shown at the end. Reserve that address so it stays assigned to the Pi. You can use the password printed by the installer to log in, or set a new one in the next step.

On Pi-hole v6, the web interface is served by FTL itself (there is no separate `lighttpd` service). It listens on ports **80** and **443**, and the admin UI lives at `/admin/`:

- `http://<pi-ip>/admin/`
- `https://<pi-ip>/admin/` (a self-signed certificate by default)

When a client is already using Pi-hole for DNS, `http://pi.hole/admin/` also works. Settings live in `/etc/pihole/pihole.toml`. Prefer the web interface or the CLI over editing that file by hand, because `pihole-FTL` will validate changes for you:

```bash
sudo pihole-FTL --config <key.name> <value>
```

For example:

```bash
sudo pihole-FTL --config dns.dnssec true
```

See the [FTL configuration reference](https://docs.pi-hole.net/ftldns/configfile/).

<p>
<img src="https://i.imgur.com/9nxbgkv.png" height="80%" width="80%" alt="Pi-hole installer completion screen, with the admin URL and password">
</p>

Set (or change) the web interface password. In **Pi-hole v6** the command is:

```bash
pihole setpassword
```

It prompts for a new password and a confirmation. To set a password in one line, put it in single quotes:

```bash
pihole setpassword 'your-password'
```

A blank entry at the prompt removes the password, which is not recommended on a network you do not fully trust.

> Note: older guides and the screenshot below show the v5 command `pihole -a -p`. That option was removed in v6.

<p>
<img src="https://i.imgur.com/pOjI5id.png" height="80%" width="80%" alt="Setting the Pi-hole web interface password at the command line">
</p>

Next, make sure Pi-hole itself is up to date:

```bash
pihole -up
```

<p>
<img src="https://i.imgur.com/QYUn9Ov.png" height="80%" width="80%" alt="Updating Pi-hole with pihole -up">
</p>

## Block lists

The default Steven Black list that ships with Pi-hole is a good start. Adding a well-maintained list (or a small set of them) makes blocking more effective. After any list change, update Gravity so FTL loads the new domains.

### Firebog lists

The original version of this guide used lists from [https://firebog.net/](https://firebog.net/). That approach still works. Prefer the green-ticked lists; skip entries that are struck through, because those are more likely to block the wrong things and break websites.

Open a browser, go to your Pi-hole admin page, and log in:

`http://<pi-ip>/admin/`

<p>
<img src="https://i.imgur.com/rIKryND.png" height="80%" width="80%" alt="Pi-hole web interface login and dashboard">
</p>

Open another tab and go to [https://firebog.net/](https://firebog.net/).

<p>
<img src="https://i.imgur.com/EiGFPQI.png" height="80%" width="80%" alt="The Firebog website, a directory of DNS block lists">
</p>

In the Pi-hole web interface, open the Lists page (on older versions this was the "Adlists" tab). Paste list URLs into the address field and add them.

<p>
<img src="https://i.imgur.com/fLsNouD.png" height="80%" width="80%" alt="Adding a block list URL in the Pi-hole Lists page">
</p>

Copy at least the green-ticked lists (this guide also included the blue options). Avoid the ones with lines through them.

<p>
<img src="https://i.imgur.com/l3W2CxM.png" height="80%" width="80%" alt="Firebog list categories, with recommended green-ticked lists">
</p>

<p>
<img src="https://i.imgur.com/4xqgkAk.png" height="80%" width="80%" alt="Block list URLs added to Pi-hole">
</p>

Once the URLs are added, update Gravity (the compiled list of blocked domains). In a terminal, run:

```bash
pihole -g
```

<p>
<img src="https://i.imgur.com/ykySgAL.png" height="80%" width="80%" alt="Updating Gravity with pihole -g">
</p>

Back on the dashboard, you should see many more domains on the block list.

<p>
<img src="https://i.imgur.com/MDrCy5m.png" height="80%" width="80%" alt="Pi-hole dashboard showing an increased count of blocked domains">
</p>

### HaGeZi Multi Pro

A simpler, current approach is to add [HaGeZi's Multi Pro](https://github.com/hagezi/dns-blocklists) list. Multi Pro is the author's recommended "extended protection" list: ads, trackers, telemetry, and a range of malicious domains, without jumping to the more aggressive Pro++ or Ultimate lists that are more likely to break sites.

In the web interface, open **Lists**, paste the official Adblock-format URL (the format HaGeZi lists for Pi-hole), and add it:

```
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/pro.txt
```

Then update Gravity:

```bash
pihole -g
```

After Gravity finished, the dashboard showed about **310,000** blocked domains at time of writing (the default list plus Multi Pro; the exact count changes as the lists are updated). If a site you need is blocked, use the query log to find the domain and allow it.

<!-- screenshot: HaGeZi Multi Pro added on the Lists page, then the dashboard domain count after pihole -g -->

## Point your devices to Pi-hole

Once the installer has been run, configure your router so DHCP clients use Pi-hole as their DNS server. That router setting is the easiest way to give every device on the LAN ad blocking without touching each one.

If your router does not let you set the DNS server, you can use Pi-hole's built-in DHCP server; be sure to disable DHCP on your router first. As a last resort, you can set each device to use Pi-hole as its DNS server manually.

Each device is a little different. You may need to set DNS to your Raspberry Pi by hand, especially if you do not control the router.

Example: open the device's network settings, find DNS, remove the preset resolvers, add `<pi-ip>`, and save. Repeat on any other device you want to filter.

<p>
<img src="https://i.imgur.com/xLhmDPD.png" height="80%" width="80%" alt="Example of setting a device's DNS server to the Raspberry Pi">
</p>

## Unbound: a private recursive DNS resolver

By default, Pi-hole forwards lookups it does not block to an upstream provider such as Quad9. That is convenient, but it also means that provider sees every name your network resolves. [Unbound](https://docs.pi-hole.net/guides/dns/unbound/) is a recursive resolver you run on the same Pi. After a name passes Pi-hole's block lists, Unbound walks the DNS tree itself (root, TLD, then authoritative servers) instead of sending the full query to a third party.

The steps below follow the official Pi-hole Unbound guide. Unbound will listen only on `127.0.0.1` port **5335**, and Pi-hole will use `127.0.0.1#5335` as its upstream.

### Optional: test that you can reach a root server

Some ISPs or routers intercept outbound DNS on port 53 and steer it to their own resolvers, which can make Unbound fail in confusing ways. The official guide suggests testing against `a.root-servers.net` (`198.41.0.4`) before you install Unbound:

```bash
dig @198.41.0.4 . NS +norec +time=3
```

You want a referral-style answer (the `aa` flag set, `ra` not set). If this times out or looks proxied, fix that path first. See the [official guide](https://docs.pi-hole.net/guides/dns/unbound/) for the follow-up TCP and `version.bind` checks.

### Install Unbound

```bash
sudo apt install unbound
```

On Raspberry Pi OS, the `dns-root-data` package should install the root hints and keep them updated.

### Configure Unbound

Create `/etc/unbound/unbound.conf.d/pi-hole.conf` with the official Pi-hole configuration. It listens on `127.0.0.1#5335`, enables DNSSEC, and marks RFC1918 and documentation ranges as private so they are not returned from public DNS.

```
server:
    # If no logfile is specified, syslog is used
    # logfile: "/var/log/unbound/unbound.log"
    verbosity: 0

    interface: 127.0.0.1
    port: 5335
    do-ip4: yes
    do-udp: yes
    do-tcp: yes

    # May be set to no if you don't have IPv6 connectivity
    do-ip6: yes

    # You want to leave this to no unless you have *native* IPv6. With 6to4 and
    # Terredo tunnels your web browser should favor IPv4 for the same reasons
    prefer-ip6: no

    # Use this only when you downloaded the list of primary root servers!
    # If you use the default dns-root-data package, unbound will find it automatically
    #root-hints: "/var/lib/unbound/root.hints"

    # Trust glue only if it is within the server's authority
    harden-glue: yes

    # Require DNSSEC data for trust-anchored zones, if such data is absent, the zone becomes BOGUS
    harden-dnssec-stripped: yes

    # Don't use Capitalization randomization as it known to cause DNSSEC issues sometimes
    # see https://discourse.pi-hole.net/t/unbound-stubby-or-dnscrypt-proxy/9378 for further details
    use-caps-for-id: no

    # Reduce EDNS reassembly buffer size.
    # IP fragmentation is unreliable on the Internet today, and can cause
    # transmission failures when large DNS messages are sent via UDP. Even
    # when fragmentation does work, it may not be secure; it is theoretically
    # possible to spoof parts of a fragmented DNS message, without easy
    # detection at the receiving end. Recently, there was an excellent study
    # >>> Defragmenting DNS - Determining the optimal maximum UDP response size for DNS <<<
    # by Axel Koolhaas, and Tjeerd Slokker (https://indico.dns-oarc.net/event/36/contributions/776/)
    # in collaboration with NLnet Labs explored DNS using real world data from the
    # the RIPE Atlas probes and the researchers suggested different values for
    # IPv4 and IPv6 and in different scenarios. They advise that servers should
    # be configured to limit DNS messages sent over UDP to a size that will not
    # trigger fragmentation on typical network links. DNS servers can switch
    # from UDP to TCP when a DNS response is too big to fit in this limited
    # buffer size. This value has also been suggested in DNS Flag Day 2020.
    edns-buffer-size: 1232

    # Perform prefetching of close to expired message cache entries
    # This only applies to domains that have been frequently queried
    prefetch: yes

    # One thread should be sufficient, can be increased on beefy machines. In reality for most users running on small networks or on a single machine, it should be unnecessary to seek performance enhancement by increasing num-threads above 1.
    num-threads: 1

    # Ensure kernel buffer is large enough to not lose messages in traffic spikes
    so-rcvbuf: 1m

    # Ensure privacy of local IP ranges
    private-address: 192.168.0.0/16
    private-address: 169.254.0.0/16
    private-address: 172.16.0.0/12
    private-address: 10.0.0.0/8
    private-address: fd00::/8
    private-address: fe80::/10

    # Ensure no reverse queries to non-public IP ranges (RFC6303 4.2)
    private-address: 192.0.2.0/24
    private-address: 198.51.100.0/24
    private-address: 203.0.113.0/24
    private-address: 255.255.255.255/32
    private-address: 2001:db8::/32
```

The `private-address` lines above are the standard ranges from the official Pi-hole Unbound guide (RFC1918, link-local, and documentation prefixes). They are not addresses from a particular home network.

Start Unbound and test it:

```bash
sudo service unbound restart
dig pi-hole.net @127.0.0.1 -p 5335
```

The first lookup can be slow. Later queries, especially under the same TLD, should be much faster. You can also check DNSSEC:

```bash
dig fail01.dnssec.works @127.0.0.1 -p 5335
dig +ad dnssec.works @127.0.0.1 -p 5335
```

The first command should return `SERVFAIL` and no IP address. The second should return `NOERROR`, an address, and the `ad` (Authentic Data) flag.

<!-- screenshot: Unbound dig test against 127.0.0.1 port 5335 -->

### Point Pi-hole at Unbound

In the web interface, go to **Settings > DNS**. Set a custom upstream of `127.0.0.1#5335` and untick every other upstream provider. Save and apply.

On Pi-hole v6 you can do the same from the CLI:

```bash
sudo pihole-FTL --config dns.upstreams '["127.0.0.1#5335"]'
```

<!-- screenshot: Pi-hole Settings > DNS with only 127.0.0.1#5335 as the upstream -->

To confirm Pi-hole is forwarding to Unbound:

```bash
dig en.wikipedia.org @127.0.0.1
sudo tail /var/log/pihole/pihole.log
```

You want to see the query forwarded to `127.0.0.1#5335` and a reply coming back from there.

### Disable `unbound-resolvconf` (Debian 11 and later, including Debian 13)

Debian-based releases can install `openresolv` in a way that writes Unbound into `/etc/resolv.conf` as `nameserver 127.0.0.1` *without* port 5335. That breaks local resolution. The official guide's workaround:

```bash
systemctl is-active unbound-resolvconf.service
sudo systemctl disable --now unbound-resolvconf.service
sudo sed -Ei 's/^unbound_conf=/#unbound_conf=/' /etc/resolvconf.conf
sudo rm /etc/unbound/unbound.conf.d/resolvconf_resolvers.conf
sudo service unbound restart
```

`systemctl is-active` may report `active`, `inactive`, or that the unit was not found. The disable step is only needed if the service exists.

If Unbound logs a warning that `so-rcvbuf 1048576 was not granted`, the official guide has a short sysctl fix for `net.core.rmem_max`.

## Tailscale: ad blocking away from home

[Tailscale](https://tailscale.com/docs/solutions/block-ads-all-devices-anywhere-using-raspberry-pi) gives your devices a private overlay network (a tailnet). If the Pi is on that tailnet and you set Pi-hole as the tailnet DNS server, a phone on cellular or a laptop on public Wi-Fi can keep using the same block lists without opening any ports on your router.

### Install Tailscale on the Pi

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --accept-dns=false
```

`--accept-dns=false` matters: the Pi is the DNS server, so it should not be told to use itself through MagicDNS in a loop. The first `tailscale up` prints a login URL. Open it, sign in, and confirm the Pi appears on the Machines page of the Tailscale admin console.

For a device that should stay connected (a Pi, NAS, or similar), you can disable key expiry on that machine in the admin console so it does not drop off when a key expires. Only do that for hosts you trust.

### Let Pi-hole answer on the tailnet interface

Devices on the tailnet reach the Pi on its Tailscale address as well as on `<pi-ip>`. In the Pi-hole web interface, go to **Settings > DNS**, switch the page from Basic to **Expert**, and under Interface settings enable **Permit all origins**.

Only do this if the Pi is not exposed to the public internet (no port forwarding, no UPnP). Protect the admin UI with a strong password, as already set with `pihole setpassword`.

### Use Pi-hole as the tailnet DNS server

In the Tailscale admin console, open the **DNS** page. Under Nameservers, add a custom nameserver and set it to the Pi's **Tailscale IP** (shown on the Machines page; this guide uses `<pi-tailscale-ip>` as the placeholder). Enable **Override DNS servers** (the control may also be labelled Override local DNS).

When a phone or laptop is connected to the tailnet, its DNS goes to Pi-hole and ads stay blocked away from home. When Tailscale is disconnected, the device falls back to whatever DNS the local network provides.

<!-- screenshot: Tailscale admin console DNS page, custom nameserver set to the Pi, Override DNS enabled -->

## Subnet router

A subnet router lets tailnet devices reach other machines on your LAN that do not run Tailscale (a printer, a NAS, a game console, and so on). The Pi already sits on both networks, so it is a natural place to advertise the LAN route.

Enable IPv4 and IPv6 forwarding, then advertise your LAN subnet. Replace `<your-LAN-subnet>` with your network prefix (for example, the first three octets of your LAN, with `.0` as the last octet):

```bash
echo -e 'net.ipv4.ip_forward = 1\nnet.ipv6.conf.all.forwarding = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf && sudo sysctl -p /etc/sysctl.d/99-tailscale.conf && sudo tailscale set --advertise-routes=<your-LAN-subnet>/24
```

The route is advertised but not used until you approve it. In the Tailscale admin console, open **Machines**, select the Pi, and approve the subnet route.

On each client that should use that route, enable **Use Tailscale subnets** (the wording in the Tailscale app on macOS and iOS). On Linux, the equivalent is accepting advertised routes, for example:

```bash
sudo tailscale set --accept-routes
```

<!-- screenshot: Tailscale admin console, subnet route on the Pi approved -->

Do not advertise your LAN to a tailnet that includes people or devices you would not already allow on your home network.

## Troubleshooting

### FTL NTP client rejects a jittery clock

Pi-hole v6 includes its own NTP client (enabled by default as `ntp.sync.active` in `/etc/pihole/pihole.toml`). On a connection with a lot of latency jitter, such as cellular or 5G home internet, you may see a warning like:

```
Warning in NTP client: Standard deviation of time offset is too large, rejecting synchronization
```

FTL is refusing to step the clock because its samples do not agree closely enough. That is often harmless if the operating system is already keeping time. Check the system clock first:

```bash
timedatectl
```

If `timedatectl` shows the clock synchronized (for example, via `systemd-timesyncd`), you can leave system time alone and turn off FTL's NTP client so it stops fighting the jitter:

```bash
sudo pihole-FTL --config ntp.sync.active false
```

You can also disable it under **Settings > All Settings > Network Time Sync** (switch the page to Expert if you do not see All Settings). The official [NTP guide](https://docs.pi-hole.net/guides/misc/ntp/) describes the client, server, and related options. Raspberry Pi boards typically have no battery-backed hardware clock, so it is worth confirming `timedatectl` still reports a synced clock after a reboot.

<!-- screenshot: timedatectl showing a synchronized clock, and the FTL NTP warning in the Pi-hole diagnosis log -->

### Common checks

- Run the following; it should show the blocking and DNS services as active.

  ```bash
  pihole status
  ```
- If the admin page does not load, confirm you are using `http://<pi-ip>/admin/` (or HTTPS on port 443), not the bare IP with no path.
- If clients have no DNS after enabling Unbound, confirm Unbound is running, Pi-hole's only upstream is `127.0.0.1#5335`, and the `unbound-resolvconf` workaround above has been applied.
- If ads are blocked on the LAN but not on a phone away from home, confirm the phone is connected to Tailscale, the tailnet nameserver is `<pi-tailscale-ip>`, and Override DNS is on.
- If a tailnet device cannot reach a LAN host that is not running Tailscale, confirm the subnet route is approved and that client has **Use Tailscale subnets** enabled.

## What I learned

- A basic Pi-hole install is only the first step. The resolver you place behind it matters just as much as the block lists in front of it.
- Running Unbound on the same Pi means those lookups no longer go to a public DNS provider. The first query for a new TLD can be slower; after that, caching on both Unbound and Pi-hole makes it feel local.
- Pi-hole v6 changes daily-driver habits: the password command is `pihole setpassword`, the web UI is built into FTL on ports 80 and 443 at `/admin/`, and configuration lives in `pihole.toml` and `pihole-FTL --config`.
- One well-maintained list such as HaGeZi Multi Pro is easier to reason about than a long stack of mixed lists, and Gravity still needs a refresh after every change.
- You do not need to open inbound ports on a router to use Pi-hole away from home. Tailscale plus "override local DNS" was enough for a phone on cellular, and the subnet router covers LAN devices that cannot run a Tailscale client.
- FTL's built-in NTP client is not always the right timekeeper on a jittery link. If `timedatectl` already shows a synced clock, disabling `ntp.sync.active` clears the warning without giving up accurate system time.

## Future ideas

- **HTTPS for the admin console with a Tailscale certificate.** v6 already serves HTTPS on port 443 with a self-signed certificate, which browsers will warn about. A certificate issued for the Pi's Tailscale name (`tailscale cert`) would let you reach the UI over the tailnet without that warning, still without exposing the console to the public internet.
- **Monitoring.** Export query and blocking stats, or at least keep an eye on the dashboard and diagnosis log, so a failed Gravity update or a stuck Unbound service does not go unnoticed.
- **Tighter interface listening.** "Permit all origins" is the straightforward way to serve the tailnet, but only while the Pi stays off the public internet. A more locked-down listen mode is worth revisiting if the network layout changes.
- **More documentation in this repo.** Follow-up notes for allowlists, a second-site or backup resolver, or a recorded upgrade from one Pi-hole version to the next.

## References

- [Pi-hole documentation](https://docs.pi-hole.net/)
- [The `pihole` command](https://docs.pi-hole.net/main/pihole-command/)
- [FTL configuration (`pihole.toml` and `pihole-FTL --config`)](https://docs.pi-hole.net/ftldns/configfile/)
- [Run Unbound as a recursive resolver](https://docs.pi-hole.net/guides/dns/unbound/)
- [Pi-hole NTP settings](https://docs.pi-hole.net/guides/misc/ntp/)
- [Tailscale: block ads from anywhere with a Raspberry Pi](https://tailscale.com/docs/solutions/block-ads-all-devices-anywhere-using-raspberry-pi)
- [Tailscale subnet routers](https://tailscale.com/docs/features/subnet-routers)
- [HaGeZi DNS blocklists](https://github.com/hagezi/dns-blocklists)
- [Quad9](https://quad9.net/)
- [Firebog](https://firebog.net/)
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
