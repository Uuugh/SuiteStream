# Homelab: system and layout

Richard Friendlich, compiled 2026-12-04. Devices: TaichiPVE, ElitePVE, YOGA_9I. Companion files in this folder: `reservations-10.10.81.csv` (all 73 dnsmasq reservations), `docker-containers.md`, `storage-ids.md`, `Homelab system and layout.pdf` (print version). Runbook secrets are not included.

Conventions: Proxmox guest ID = last octet of the guest IP (Taichi 101-150, Elite 200s). A router at 10.10.81.N serves 10.10.N.0/24, except Merlin (192.168.0.0/16, temporary) and DD-WRT (10.10.1.0/24).

## 1.1 TaichiPVE (Proxmox 9.2.24, 10.10.81.100, was 192.168.0.100)
- Board/CPU: ASRock X570 Taichi; AMD Ryzen 9 5950X (32 threads) @ 5.08 GHz
- Memory: 64 GiB ECC: Kingston KSM32ED8/16HD 16 GB x2 (3200) + KSM26ED8/16ME 16 GB x2 (2666), mixed kits
- GPU: MSI Radeon RX 560 4GT LP OC (Polaris, 4 GB, low profile), PCI 0000:0f:00.0 (card1, renderD128). Not bound to a VM. Crashes the host when used by CT109 (5.2)
- TV tuner / optical: Hauppauge 1229 WinTV-HVR-2255; Optiarc drive (sr0)
- HBA/DAS: LSI SAS9207-8e (8-port external) to EMC KTN-STL3 DAS (VNX 15-slot DAE controller card PN 303-108-000E, SAS/SATA 6 Gb/s, PSU 071-000-518). SATA drives on interposer caddies 303-116-003D with a PMC PM8303 SATA multiplexor feeding both controllers. The Lenovo SA120 is gone; all NAS_POOL disks moved to the KTN-STL3
- UPS: CyberPower CP1500PFCLCD (USB 0764:0501); NUT netserver on the host, UPS name cps, port 3493; clients use cps@host
- Network: vmbr0, VLAN aware, autostart, port nic0 (enp9s0), no VLAN IDs. Wake-on-LAN MAC A8:A1:59:02:0D:E8. Host Wi-Fi TaichiServer_wlan 10.10.81.99 (MAC 50:E0:85:F4:33:7D)
- Kernel cmdline: `quiet amdgpu.runpm=0 amd_iommu=on iommu=pt zswap.enabled=1 zswap.compressor=zstd zswap.zpool=zsmalloc zswap.max_pool_percent=20` (runpm=0 was added to test whether RX 560 power-down triggers the freezes; it did not help)
- Live (Pulse): CPU 14%, memory 41% (25.8/62.7 GB), disk 80%, 58 C, uptime 16d 12h; 4 VMs, 9 LXCs
- Storage: SSD_POOL (ZFS mirror of 2 Kingston 238.5G, /mnt/SSD; datasets cloud, docker, security, system); NAS_POOL (4 x raidz1 of 3 disks, 12 disks, /mnt/NAS, on the KTN-STL3). Drives, serials, UUIDs: `storage-ids.md`

## 1.2 ElitePVE (HP Elite Mini 800 G9, Proxmox 9.2.25)
- Hardware: Intel Core i5-13500T, 16 GB, 256 GB. Serial MXL4181WQ3, product 8B3C6AW. Flex IO v2 2.5 GbE (M74416 / L83414-002). Intel iGPU only
- nic0: PCI 0000:04:00.0 Intel I225-V 2.5 GbE; no carrier yet. Planned LAN
- nic1: PCI 0000:00:1f.6 Intel I219-LM 1 GbE; active, backs management bridge vmbr0 today. Planned WAN (modem in bridge mode)
- Wi-Fi: built in; SSID Elite-Recovery, host 10.10.99.1/24 (separate from the LAN). Purpose (owner): reach the Elite if the OPNsense VM goes down. Adapter, WPA, DHCP, reachability not decided
- Live (Pulse): CPU 0.3%, memory 11% (1.73/15.3 GB), disk 74%, 39 C, uptime 13d 16h; 0 VMs, 2 LXCs (both stopped)

## 1.3 YOGA_9I (Lenovo Yoga 9 2-in-1 14ILL10 Aura Edition, type 83LC, model 83LC0005US)
- Compute: Intel Core Ultra 7 258V; Intel Arc 140V; 32 GB LPDDR5X-8533; 1 TB M.2 2242 PCIe Gen4 SSD; Windows 11 Pro
- Other: 14" 2.8K OLED touch 120 Hz; 5 MP IR camera, fingerprint reader; Wi-Fi 7, Bluetooth 5.4; backlit English keyboard; Cosmic Blue; 1 year warranty
- LAN: MAC 04:F0:EE:43:E1:B2, 10.10.81.20 (was 192.168.0.20), hostname Yoga_9i. Runs llama.cpp locally (works offline)

## 2. Network
```
Internet -- ISP modem (bridge mode)
  |  1 GbE
ElitePVE nic1 (I219-LM) = WAN
  |
OPNsense VM on ElitePVE: LAN 10.10.81.1/24  (dnsmasq DHCP, NTP, OpenVPN, WireGuard)
  |
ElitePVE nic0 (I225-V 2.5GbE) = LAN --- switch (unknown)
  |
10.10.81.0/24
  +-- .3 .4 .5     Deco X20 mesh
  +-- .6 .7 .8 .9 .10 .12   next-hop routers (2.2), each with a static route
  +-- .20          Yoga_9i
  +-- .99 .100-.150  TaichiPVE and guests (3.1)
  +-- .202 EliteNetwork, .209 EliteAI, .210 EliteDebianLXC; OPNsense VM .1, Home Assistant, Elite host TBD
  Separate: Elite-Recovery Wi-Fi 10.10.99.0/24 (Elite host .1)
```

### 2.1 Address rules
- VPN subnets inside 10.10.202.0/24 (matches LXC .202), one aligned block per tunnel: OpenVPN 10.10.202.64/26 (.64-.127), tunnel address .65; WireGuard 10.10.202.128/26 (.128-.191), tunnel address .129. .0-.63 and .192-.255 unused. Ports and peers not given
- .1 OPNsense; .2 unused (Elite host address not chosen); .201-.210 Elite guests; other addresses with a reservation are in 3.1 and `reservations-10.10.81.csv`; no reservation: .18, .19, .21, .29, .40, .42 and others not listed there

### 2.2 Next-hop routers (System > Gateways, System > Routes)
| Device | MAC | LAN IP | Gateway name | Static route to |
|---|---|---|---|---|
| ASUS RT-AC3200 Merlin (current router 192.168.0.1; broadcasts 192.168.0.x until migration ends) | 2C:4D:54:B2:0A:C0 (verify) | .6 | MERLIN_LEGACY | 192.168.0.0/16 (temporary) |
| D-Link DIR-632A, DD-WRT | 5C:D9:98:60:12:90 | .7 | DDWRT_TRAVEL | 10.10.1.0/24 |
| Edimax travel router | 80:1F:02:DA:B4:59 | .8 | EDIMAX_TRAVEL | 10.10.8.0/24 |
| Fenvi MT7921 travel router | 90:DE:80:59:74:52 (verify) | .9 | FENVI_TRAVEL | 10.10.9.0/24 |
| Alfa MT7612U travel router | 00:C0:CA:B2:EE:49 (verify) | .10 | ALFA_TRAVEL | 10.10.10.0/24 |
| Raspberry Pi 4 (wlan0 DC:A6:32:28:02:1E; eth0 .13 DC:A6:32:28:02:1C) | wlan0 | .12 | PI4_TRAVEL | 10.10.12.0/24 |
| Raspberry Pi B (not a router) | B8:27:EB:C7:69:D3 | .11 | | |
| TP-Link Deco X20 x3: Basement, 1stFloor, 2ndFloor | C0:06:C3:2F:18:08, C0:06:C3:2F:17:C0, C0:06:C3:2F:18:0C | .3 .4 .5 | | |

Gateway fields: Interface LAN, IPv4, Upstream Gateway unchecked, Far Gateway unchecked, Disable Gateway Monitoring checked at first (uncheck Disabled once the router answers), leave the WAN gateway alone. In Routes pick the named gateway. After saving, System > Routes > Status must still show the internet default via WAN; ping each next hop since monitoring is off.

### 2.3 OPNsense on ElitePVE (VM; FreeBSD cannot run as an LXC)
| Setting | New | Old / today (runbook, Pulse, ASUS) |
|---|---|---|
| LAN | 10.10.81.0/24, gateway 10.10.81.1 | 192.168.0.0/24, gateway 192.168.0.1 |
| WAN | nic1 to modem in bridge mode; ISP address by DHCP (owner) | |
| DHCP | dnsmasq, 73 reservations; dynamic pool and lease not chosen | ASUS: pool .2-.254, lease 86400, domain WORKGROUP, 72 manual entries (max 128), WINS blank, router IP not advertised |
| DNS | Technitium moves to 10.10.81.202 and DNS 1 = 10.10.81.202; DNS 2 and upstream not chosen | DNS 1 192.168.0.102 (Technitium on CT102), DNS 2 1.1.1.1. Technitium: zone uuugh.com, DoT forwarders Quad9 and Cloudflare, hagezi and StevenBlack blocklists |
| NTP | OPNsense NTP; ntp container goes away | cturra/ntp: time.cloudflare.com, time.google.com, pool.ntp.org, TZ America/New_York |
| VPN | OPNsense WireGuard (10.10.202.128/26) and OpenVPN (10.10.202.64/26) | wg-easy on CT102: 51820/udp, UI 51821, WG_HOST uuugh.com, clients 192.168.102.x; router forwarded 51820 to .102; peer list not in the runbook |
| Public names / NAT | Recreate as OPNsense NAT with new addresses | Cloudflare DDNS: uuugh.com, bedrock.uuugh.com, minecraft.uuugh.com, bitorbytes.com; wildcard *.uuugh.com via DNS-01. Forwards: RustDesk to .120, Minecraft 19132 and 25565 to .108, WireGuard 51820 to .102; 80/443 to .140 looks stale |
| Routing | Enable "Bypass firewall rules for traffic on the same interface" (next hops share the LAN with clients) | Runbook lists static route 192.168.1.0/24 via 192.168.0.1 |

## 3.1 Proxmox guests
IP and MAC from the reservations; start, cores, RAM, privilege from the runbook configs; state and load from Pulse. Cores / RAM, swap where set. Taichi guests are on the Solidigm and Kioxia thin pools.

| Guest | IP .x | MAC | Cores / RAM | Disk (used) | Boot | Priv | State, load | Contents |
|---|---|---|---|---|---|---|---|---|
| 101 TaichiBackups (Pulse, runbook: TaichiPBS) | .101 | BC:24:11:84:22:F1 | 2 / 4 GB, swap 6 GB | 19G (39%) | onboot 1, order 1 | unpriv | running | PBS :8007, NUT client; nesting |
| 102 TaichiNetwork | .102 | 3E:AC:5F:76:4F:B5 | 2 / 4 GB, swap 6 GB; mem 27% | 32G (50%) | onboot 1, order 2 | not stated | running; CPU 4.8% | fuse+nesting, /dev/net/tun, group NAS_POOL_Dependant; utility stack (3.2), moves to Elite |
| 103 TaichiNextcloud (Pulse, runbook: TaichiNAS) | .103 | DE:3D:65:8E:27:AE | 4 / 8 GB, swap 6 GB; mem 16% | 32G (63%) | onboot 1, order 3 | priv | running; CPU 3% | fuse+nesting; no Nextcloud in the runbook |
| 104 | - | - | - | - | - | - | vacant | created as TaichiOffice (Debian LXC) |
| 105 TaichiSecurity | .105 | BC:24:11:02:CE:18 | 4 / 8 GB, swap 6 GB; mem 48% | 32G (51%) | onboot 1, order 3 | priv | running; CPU 46% | Wazuh (docker net 10.10.14.0/24), ClamAV, Frigate; GPU lines commented out |
| 106 TaichiMedia | .106 | BC:24:11:67:E5:8E | 6 / 10 GB, swap 6 GB; mem 28% | 32G (79%) | onboot 1, order 3 | priv | running; CPU 1.8% | Emby, synthiptv, bookorbit, Immich, Mealie; HDHomeRun FLEX 4K tuner on the network |
| 107 TaichiServarr | .107 | BC:24:11:EA:81:E6 | 6 / 8 GB, swap 9 GB; mem 56% | 32G (68%) | onboot 0, order 3 | unpriv | running; CPU 2.5% | gluetun, qbittorrent, *arr, metube |
| 108 TaichiGaming | .108 | BC:24:11:12:70:09 | 2 / 4 GB, swap 6 GB; mem 13% | 32G (29%) | onboot 1, order 3 | priv | running; CPU 4.5% | Crafty (Minecraft) 19132, 25565 |
| 109 TaichiAI | .109 | BC:24:11:FE:AD:D1 | 8 / 24 GB, swap 2 GB | 32G (local-lvm) | onboot 1, order 3 | priv | stopped | /dev/dri/card1 gid 44, renderD128 gid 993; runbook: Ollama 0.40.16 (:11434, qwen3:4b), wyoming-whisper (:10300); plan: llama.cpp |
| 110 TaichiDebianLXC | .110 | BC:24:11:A4:35:6F | 2 / 4 GB, swap 6 GB | 32G | onboot 0, order 3 | priv | stopped | /dev/dri and /dev/kfd lines, Cockpit :9090, dockge, jellyfin |
| 120 TaichiMediaPC (VM) | .120 | BC:24:11:D6:EE:F5 | 4 / 8 GB; mem 51% | 65G (in guest C: 94%, E: 64%, D: 47%) | onboot 1, order 4 | VM | running | Win11 q35 OVMF; hostpci1 0000:10:00 passed through; hostpci0 (RX 560, Polaris21.rom) commented out; RustDesk 21115-21119; USB Logitech, webcam, yoke, ASMedia dock |
| 121 WinXP (VM) | - | - | - | - | - | VM | runbook only |  |
| 122 TaichiWin7 (VM) | .122 | BC:24:11:01:B9:AC | - | - | - | VM | not in Pulse |  |
| 123 TaichiWin10 (VM) | .123 | 8A:35:D9:66:35:24 | - | - | - | VM | not in Pulse |  |
| 124 TaichiWin11 (VM) | .124 | 06:7A:4F:D0:DD:AE | - | - | - | VM | not in Pulse |  |
| 130 TaichiMacOS (VM) | .130 | 56:14:DC:12:80:40 | 4 (runbook), 12 (Pulse) / 16 GB | 100G | - | VM | stopped | OpenCore macOS |
| 140 TaichiDebian (VM) | .140 | 82:4D:47:83:AE:7E | 4 / 8 GB | 20G | order 3 | VM | stopped | Debian 12 (debian-12.11.0 netinst ISO) |
| 150 TaichiParrotOS (VM) | .150 | BC:24:11:C1:4D:9C | 4 / 8 GB | 32G | - | VM | stopped | ParrotOS |
| 202 EliteNetwork | .202 | - | - | - | - | LXC | planned | Utility stack migrated from CT102 |
| 209 EliteAI | .209 | - | 2 / - | 32G | - | LXC | stopped | Plan: OpenCode + LiteLLM (always on) |
| 210 EliteDebianLXC | .210 | - | 2 / - | 32G | - | LXC | stopped | Reuse or recreate: open |
| OPNsense VM (the router) | .1 | - | - | - | - | VM | planned | LAN 10.10.81.1/24; guest ID not chosen (Proxmox IDs start at 100, so not 1) |
| Home Assistant LXC | TBD | - | - | - | - | LXC | planned | ID and IP not chosen |

## 3.2 Docker containers
57 containers on 6 LXC hosts: see `docker-containers.md`.

## 3.3 Backups, services, tooling (Taichi runbook)
- Storages: local (dir /var/lib/vz); local-lvm (lvmthin, vg pve); solidigm (lvmthin); backups_pbs (pbs, server 192.168.0.101 (old address; CT101 is now 10.10.81.101, repoint), datastore backups_pbs, namespace Taichi, user backup@pbs); asmedia (dir /mnt/asmedia, backup only)
- PBS: namespaces Taichi and Elite. PVE job to backups_pbs 02:00 daily, snapshot mode, excludes CT101 (schedule table says 00:10). GC and prune 00:00: last 3, daily 5, weekly 3, monthly 1. Host root via proxmox-backup-client 00:05
- Other backups: Kopia 01:00 cloud, 02:00 media, 00:30 docker/system to asmedia. Sanoid hourly 24, daily 7, weekly 4; syncoid hourly at :05. Scrubs: NAS Saturday 00:01, SSD Sunday 00:01. zfs_health daily 12:00
- NPM subdomain to port: pve 8006, pbs 8007, dns 5380, wireguard 51821, auth 9000, notify 8085, dockge 5001, pulse 7655, webnut 6543, zfdash 5111, kopia 51515, coder 8443, db 8978, cloud 8080, clamav 8080, frigate 8971, security 5000, emby 8096, photos 2283, mealie 9000, portainer 9443, firefox 5800, flaresolverr 8191, seerr 5055, torrent 8080, metube 8081, crafty 8443; dashboard and ollama printed as "380" (probably a typo). NPM UI :81
- syskit: private repo Uuugh/syskit at /opt/syskit, bind-mounted into every container. Aliases common, docker, pve. Scripts: bookworm2trixie, zfs_mount_check, zfs_health, send_mail, syncoid, pbs-host-backup, asmedia mount/unmount, fancontrol.py, pvekclean. fancontrol.py and ThinkServerSA120 references are obsolete (SA120 gone)
- Monitoring: Pulse 6.9.0; all 57 containers healthy
- GPU notes: ROCm not needed or supported for the RX 560 on modern versions. Vulkan: `apt install mesa-vulkan-drivers vulkan-tools`; `vulkaninfo --summary`; amdgpu_top. The runbook has no crash logs, netconsole or llama.cpp

## 3.4 AI routing (plan)
- OpenCode: in EliteAI (CT209). Custom provider via @ai-sdk/openai-compatible pointing at the LiteLLM baseURL. OpenCode has no built-in provider failover
- LiteLLM (Elite): model_list yoga-chat, taichi-chat, claude; fallbacks e.g. `[{"yoga-chat": ["taichi-chat","claude"]}]`; num_retries, allowed_fails, cooldown_time per model. Confirm YAML against the LiteLLM docs before use
- llama.cpp: Taichi server in CT109, Vulkan build (-DGGML_VULKAN=1, -ngl 99) if the RX 560 is used; small orchestrator model on the RX 560 (4 GB VRAM), not system RAM. Yoga: local server, works with no internet
- Chain: Yoga llama.cpp, then Taichi llama.cpp, then Claude (subscription as fallback unverified). The Yoga uses its own model only when the Elite is unreachable
- Other: Home Assistant in its own Elite LXC. No Omnigent, no Open WebUI

## 4. DHCP reservations
All 73 in `reservations-10.10.81.csv` (columns ip_address, hw_address, hostname, domain, description). Old address is the same last octet on 192.168.0.x unless a description says otherwise.

## 5.1 Decided
- Router: Elite runs OPNsense; modem already in bridge mode; LAN 10.10.81.0/24; ISP address by DHCP
- Utility stack: migrate CT102 to an Elite LXC (.202): Authentik, NPM, Gotify, Technitium. wg-easy and ntp dropped. Beyond those, calendar_stream, cloudflare_ddns, rustdesk hbbs/hbbr and dockge are open. Gotify is bound to 192.168.0.102:8085; rebind to the new address
- Legacy routers: Merlin stays as 192.168.0.0/16 until migration ends; DD-WRT keeps 10.10.1.0/24

## 5.2 Taichi GPU: CT109 (privileged, /dev/dri passthrough of the RX 560) caused the freeze
Owner is certain. No kernel trace: `journalctl -k -b -1` was empty at the crash. amdgpu.runpm=0 did not prevent it; CT109 was left with a dirty filesystem. Options: (A) CPU-only on the 5950X (safe, slower, CPU already 14% busy); (B) keep debugging the RX 560 with Vulkan, needing netconsole or serial logging, each test can freeze the whole host; (C) add another low-profile GPU (owner is considering one to share across LXCs). Undecided.

## 5.3 Order of work (suggested, not agreed)
1 Settle IPs, DHCP pool and DNS. 2 Back up Elite and Taichi, get console access to Elite. 3 Build the OPNsense VM offline (WAN nic1, LAN nic0). 4 Create gateways and routes, import the CSV. 5 Migrate the utility stack. 6 Cutover: modem to Elite WAN, Merlin becomes next hop .6. 7 Bring up EliteAI, then TaichiAI model hosting. 8 Move devices off 192.168.0.x and remove the Merlin route.

## 5.4 Open items
1. Guest ID for the OPNsense VM (IP is .1); ID and IP for the Home Assistant LXC (owner called it EliteHome, unconfirmed); the Elite host address; .209 and .210 follow the pattern but are not confirmed
2. Dynamic DHCP pool and lease; DNS 2 and upstreams; confirm DNS 1 = 10.10.81.202
3. WireGuard and OpenVPN: ports, peers or users, tunnel addresses (.129 and .65 proposed)
4. Switch(es) between Elite nic0 and the LAN; how Merlin connects (LAN port or WAN) and whether its DHCP stays on during migration (double DHCP risk); verify Merlin, Fenvi and Alfa MACs on the actual interfaces
5. Elite-Recovery: adapter model, WPA, DHCP and range, access to the Proxmox and OPNsense UIs, host or OPNsense
6. Taichi GPU option A, B or C. Whether a Claude subscription can be the LiteLLM fallback. Meaning of "subscription: aiscrum and suitestream". Names written with (?): EliteHome, stable-diffusion.cpp and Whisper on TaichiAI
7. What replaces fan control for the KTN-STL3 now that the SA120 script is obsolete
8. Storage: NAS_POOL2 and BAK_POOL are referenced in the runbook but never created; sda to sdl missing from the pasted listing
9. Whether Windows VMs 121-124 are registered guests (Pulse does not list them), and whether CT209/210 are reused or recreated
10. Runbook inconsistencies: hostname (TaichiPVE.local, taichi, pve.uuugh.com); NVMe names swap between pages; storage "kioxia" used by VM configs but not in pvesm status; Samsung backup disk exFAT vs ext4; PBS job 02:00 vs 00:10; Proxmox 9.1 in the runbook vs 9.2.24 in Pulse
11. The runbook (p211 and others) holds plaintext secrets: API tokens, a Gmail app password, camera RTSP credentials, a browser sync phrase. Not copied here; consider rotating them
