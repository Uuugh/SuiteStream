# Docker containers (57 on 6 LXC hosts, Docker 29.9.x)

Source: Pulse snapshot 2026-12-04 (image names cut by the screenshot are shown as read). Part of `README.md`.

## TaichiNetwork (CT102, 10.10.81.102) (16 containers)

| Container | Image | Ports |
|---|---|---|
| authentik_postgresql | docker.io/library/postgres:16-alpine | 5432/tcp |
| authentik_server | ghcr.io/goauthentik/server:2026.8.4 | 2080->9000/tcp, 2443->944... |
| authentik_worker | ghcr.io/goauthentik/server:2026.8.4 | - |
| calendar_stream | ghcr.io/uuugh/calendarstream:beta | 8080->8080/tcp |
| calendar_stream_db | postgres:18-alpine | 5432/tcp |
| calendar_stream_updater | nickfedor/watchtower:latest | 8080/tcp |
| cloudflare_ddns | favonia/cloudflare-ddns:latest | - |
| dockge | louislam/dockge:1 | 5001->5001/tcp |
| hbbr | rustdesk/rustdesk-server:latest | - |
| hbbs | rustdesk/rustdesk-server:latest | - |
| npm | jc21/nginx-proxy-manager | 80->80/tcp, 443->443/tcp, ... |
| npm_db | linuxserver/mariadb | 3306->3306/tcp |
| ntp | cturra/ntp:latest | 123->123/udp  (goes away) |
| technitium | technitium/dns-server:latest | 80/tcp, 67/udp, 443/tcp, ... |
| utility_stack-gotify-1 | gotify/server:latest | 192.168.0.102:8085->80/tcp  (must change to 10.10.81.x) |
| wg_easy | ghcr.io/wg-easy/wg-easy | 51820->51820/udp, 51821->...  (goes away) |

## TaichiServarr (CT107, 10.10.81.107) (16 containers)

| Container | Image | Ports |
|---|---|---|
| bookshelf | ghcr.io/pennydreadful/bookshelf:hardcover | - |
| cross-seed | ghcr.io/cross-seed/cross-seed:6 | - |
| dockge | louislam/dockge:1 | 5001->5001/tcp |
| firefox | jlesage/firefox | - |
| flaresolverr | ghcr.io/flaresolverr/flaresolverr | - |
| gluetun | qmcgaw/gluetun | 2468->2468/tcp, 5055->505... |
| lidarr | linuxserver/lidarr | - |
| metube | ghcr.io/alexta69/metube | - |
| portainer | portainer/portainer-ce | 8000->8000/tcp, 9000->900... |
| prowlarr | linuxserver/prowlarr:develop | - |
| qbit_manage | ghcr.io/stuffanythings/qbit_manage:latest | - |
| qbittorrent | linuxserver/qbittorrent:5.2.3-libtorrentv1 | - |
| radarr | linuxserver/radarr | - |
| seerr | ghcr.io/seerr-team/seerr:latest | - |
| sonarr | linuxserver/sonarr | - |
| unpackerr | golift/unpackerr | - |

## TaichiNextcloud (CT103, TaichiNAS in Pulse, 10.10.81.103) (11 containers)

| Container | Image | Ports |
|---|---|---|
| cloudbeaver | dbeaver/cloudbeaver | 8978->8978/tcp |
| code_server | lscr.io/linuxserver/code-server:latest | 8443->8443/tcp |
| dockge | louislam/dockge:1 | 5001->5001/tcp |
| eurooffice | ghcr.io/euro-office/documentserver:latest | 80->80/tcp |
| heimdall | linuxserver/heimdall | 380->80/tcp, 3443->443/tcp |
| kopia | kopia/kopia:latest | 51515->51515/tcp |
| mariadb | mariadb | 3306/tcp |
| pulse | rcourtman/pulse:latest | 7655->7655/tcp |
| sync_in | syncin/server:latest | 8080->8080/tcp |
| webnut | edgd1er/webnut:latest | 6543->6543/tcp |
| zfdash | ad4mts/zfdash:latest | 5111->5001/tcp |

## TaichiMedia (CT106, 10.10.81.106) (10 containers)

| Container | Image | Ports |
|---|---|---|
| bookorbit | ghcr.io/bookorbit/bookorbit:latest | 3000->3000/tcp |
| bookorbit_db | pgvector/pgvector:pg18 | 5432/tcp |
| bookorbit_kokoro | ghcr.io/remsky/kokoro-fastapi-cpu:v0.8.0 | 8880->8880/tcp |
| dockge | louislam/dockge:1 | 5001->5001/tcp |
| emby | emby/embyserver:latest | 1900/udp, 8096->8096/tcp, ... |
| immich_machine_learning | ghcr.io/immich-app/immich-machine-learning:v3 | - |
| immich_postgres | postgres:14-vectorchord0.4.3-pgvectors0.2.0@s... | 5432/tcp |
| immich_redis | valkey:9@sha256:546304417feac0874c3dd576e... | 6379/tcp |
| immich_server | ghcr.io/immich-app/immich-server:v3 | 2283->2283/tcp |
| synthiptv | ghcr.io/dmesgnoise/synthiptv:latest | 8892->8892/tcp |

## TaichiGaming (CT108, 10.10.81.108) (2 containers)

| Container | Image | Ports |
|---|---|---|
| crafty | registry.gitlab.com/crafty-controller/crafty-4 | 5520/tcp, 8123->8123/tcp, ... |
| dockge | louislam/dockge:1 | 5001->5001/tcp |

## TaichiSecurity (CT105, 10.10.81.105) (2 containers)

| Container | Image | Ports |
|---|---|---|
| dockge | louislam/dockge:1 | 5001->5001/tcp |
| frigate | ghcr.io/blakeblackshear/frigate:stable | 5000->5000/tcp, 8554->855... |

Not Docker: TaichiBackups (CT101, TaichiPBS in Pulse) runs Proxmox Backup Server. Pulse 6.9.0; all 57 containers healthy.
