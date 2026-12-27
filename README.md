<p align="center">
  <img src="img/cover.png" alt="WARP Manager" width="100%">
</p>

# WARP Manager (ClassicDarkPack Fork)

**Selective traffic routing, custom WireGuard outbounds, GeoIP/GeoSite rules, and a built-in Ad Blocker for Linux VPSs.**

<p align="center">
  Forked from <a href="https://github.com/AminMGMT/WARP-Manager"><strong>AminMGMT/WARP-Manager</strong></a> (v1)
  <br>
  No Docker • Pure Bash • Zero changes to your tunnel or proxy configuration
</p>

> **About this fork:** This repository is a maintained fork of [AminMGMT/WARP-Manager](https://github.com/AminMGMT/WARP-Manager) (based on the v1 architecture before upstream switched to v2/v3). It keeps the **Ad Blocker** and **Cloudflare WARP** support intact while adding **Custom WireGuard outbounds**, **Iran-v2ray-rules GeoIP/GeoSite**, **multi-IP `sendThrough` preservation**, a **WARP-only toggle**, and built-in **region testing (`ipregion`)**.

---

## Install

Ubuntu / Debian:

```bash
sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/ClassicDarkPack/WARP-Manager/main/setup.sh)"
```

<details>
<summary>Manual install</summary>

```bash
git clone https://github.com/ClassicDarkPack/WARP-Manager.git
cd WARP-Manager
sudo bash install.sh
```

</details>

Open the interactive menu anytime:

```bash
sudo wm
```

---

## What's New in This Fork

- **Unified `Outbound` menu (`1  Outbound`)** — switch seamlessly between **Cloudflare WARP** and any **Custom WireGuard** config from one place (`WARP Settings` lives under `Outbound → 3  Outbound Settings`).
- **Custom WireGuard Outbounds (paste in terminal)** — paste standard `.conf` files from ProtonVPN, Surfshark, Mullvad, Windscribe, or a self-hosted WireGuard server directly in the terminal (`END` or `Ctrl+D`).
  - Runs in userspace inside `sing-box` with loop-guard mark `51889` (no extra kernel interface required).
  - Auto-names configs from `[Peer]` comments (or endpoint host/IP) and ignores commented lines (`#`).
  - Manage/delete saved configs by number in `/etc/warp-manager/wireguard/`.
- **Real IPv4 Exit IP & Country in the Header** — probes the active WireGuard outbound through a loopback-only SOCKS5 inbound (`127.0.0.1:47920`) using `api4.ipify.org` (guaranteed IPv4) and `ip-api.com` for the country code.
- **Built-in Region Test (`ipregion`)** — test whether your active outbound (or direct server IP) unlocks **Gemini, ChatGPT/OpenAI, Claude/Anthropic**, and more via [vernette/ipregion](https://github.com/vernette/ipregion).
- **GeoSite & GeoIP Rule-Sets** — powered by [FDeghy/Iran-v2ray-rules](https://github.com/FDeghy/Iran-v2ray-rules) (`release/srs/`) with automatic fallback to `SagerNet/sing-geosite` for other categories. Includes an interactive **`GeoIP / GeoSite Rules`** menu.
- **Multi-IP `sendThrough` Preservation** — automatically detects multiple public IPv4 addresses (ignoring private, Docker, CGNAT, and tunnel interfaces) and binds each `direct` outbound to its originating IP so Xray/panel `sendThrough` rules stay intact.
- **Disable WARP Only** — keep `sing-box`, `nftables`, and the **Ad Blocker** running in direct mode with `wg-quick@wgcf` stopped and disabled (`warp_enabled=0`).
- **Numbered Removal in Custom Domains** — remove domains by number (`- 1`) or name (`- example.com`), add multiple at once, or clear with `c`.
- **Ad Blocker Preserved** — uBlock Origin filter lists + bundled YouTube ad lists compiled into local binary `.srs` rule-sets with zero DNS hijacking.

---

## How It Works

It intercepts the server's outbound `TCP 80/443` and `UDP 443` traffic with **nftables TPROXY** and hands it to a local **sing-box**, which sniffs the destination domain from **TLS SNI** and **QUIC ClientHello**:

- **Ad domains** → blocked locally (`outbound: block`)
- **Selected services / custom domains / `warp_geosite` / `warp_geoip`** → routed through the active **Outbound** (`Cloudflare WARP` or `Custom WireGuard`)
- **Everything else / `direct_geosite` / `direct_geoip`** → routed **direct**, preserving the original source IP (`sendThrough`) on multi-IP servers

Your inbound proxy port, Xray/Marzban/3x-ui config, and panel are never modified — and a fail-open watchdog removes the TPROXY redirect if the engine ever becomes unhealthy.

---

## Menu Overview

```text
1  Outbound                 [WARP] or [WG: <name> (<endpoint>)]
   ├── 1  Use Cloudflare WARP
   ├── 2  Use Custom WireGuard
   ├── 3  Outbound Settings (Services, Custom Domains, White Lists,
   │      Connection, Automation, Presets, License, Status, Restart, WARP Tunnel ON/OFF)
   ├── 4  Add WireGuard Config (Paste in Terminal)
   ├── 5  Select / Manage WireGuard Configs
   ├── 6  Test Region (Gemini / AI)
   └── 7  Apply Now
2  Ad Blocker               [ON/OFF]
3  GeoIP / GeoSite Rules    (Direct/WARP GeoSite & GeoIP, Multi-IP Mode)
4  Restart All Services
5  Update
6  Uninstall
7  Exit
```

---

## Configuration (`/etc/warp-manager/manager.conf`)

```ini
# Active outbound: warp | wireguard
egress_mode=warp
# custom_wg_active=US-FREE-6.conf

# Keep WARP tunnel enabled (1) or disabled in direct mode (0)
warp_enabled=1

# GeoSite & GeoIP rule-sets (space or comma separated)
warp_geosite=sanctioned
warp_geoip=openai telegram
direct_geosite=ir category-ir
direct_geoip=ir

# Multi-IP sendThrough preservation: auto | on | off
preserve_source_ips=auto
# Optional explicit IP list (overrides auto-detection)
# source_ips=104.234.138.48 163.5.214.239 82.39.154.129
```

Provider files (`data/providers/*.conf`) also support a `geoip=` field alongside `category=` and `domains=`.

---

## CLI Commands

```bash
sudo warp-manager                         # open interactive menu (alias: sudo wm)
sudo warp-manager --refresh               # rebuild config & re-apply rules
sudo warp-manager --status                # show Outbound, Engine, and Exit IP
sudo warp-manager --diagnose              # diagnose intercepted traffic paths
sudo warp-manager --disable-warp          # disable only WARP (keep Ad Blocker/direct mode)
sudo warp-manager --enable-warp           # re-enable WARP
sudo warp-manager --import-wg FILE [NAME] # import a WireGuard .conf and activate it
sudo warp-manager --egress warp|wireguard # switch active outbound mode
sudo warp-manager --test-region           # test active outbound with ipregion (Gemini / AI)
sudo warp-manager --adblock-update        # refresh ad blocker lists now
sudo warp-manager --update                # update from ClassicDarkPack/WARP-Manager
sudo warp-manager --purge                 # uninstall completely
```

---

## Documentation

| | |
|---|---|
| [How It Works](docs/how-it-works.md) | Architecture, interception paths, tunnel safety |
| [Menu Reference](docs/menu.md) | Screens, settings, and CLI flags |
| [Providers](docs/providers.md) | Built-in provider catalogue |
| [Ad Blocker](docs/ad-blocker.md) | What it blocks, safety guard, and updates |
| [Troubleshooting](docs/troubleshooting.md) | Diagnose, rate limits, updates, uninstall |

---

## Credits & Upstream

- **Forked from:** [AminMGMT/WARP-Manager](https://github.com/AminMGMT/WARP-Manager) (original project by Amin Mohammadi)
- WARP registration powered by [wgcf](https://github.com/ViRb3/wgcf)
- GeoSite & GeoIP `.srs` rule-sets from [FDeghy/Iran-v2ray-rules](https://github.com/FDeghy/Iran-v2ray-rules) (with fallback to [SagerNet/sing-geosite](https://github.com/SagerNet/sing-geosite))
- Region testing powered by [vernette/ipregion](https://github.com/vernette/ipregion)
- YouTube ad domain lists maintained with contributions from [ClassicDarkPack](https://github.com/ClassicDarkPack)

## License

Copyright © 2026 Amin Mohammadi (AminMGMT). Modifications in this fork © 2026 ClassicDarkPack. Released under the MIT License — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
