# Homelab Journey

Welcome to my hands-on homelab learning project. This repository is both a map of the current setup and a record of what I learned as it changed. If you are new to homelabs, start with the journey and hardware generations, then follow the architecture from the physical host to its Proxmox guests and the services running in them. The path branches at the guest level: AdGuard Home and LinkStack have their own guests, while Docker applications run together in a Debian LXC. The **[Docker Media Server repository](https://github.com/eddycak37/Docker-Media-Server)** has the detailed technical guide for that Docker environment.

[![Proxmox VE](https://img.shields.io/badge/virtualization-Proxmox%20VE-E57000)](https://www.proxmox.com/en/proxmox-virtual-environment/overview)
[![Docker](https://img.shields.io/badge/containers-Docker-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/)
[![Status](https://img.shields.io/badge/project-ongoing-brightgreen)](#looking-ahead)

## Table of contents

- [My homelab journey](#my-homelab-journey)
- [Generation One: HP ProDesk 600 G3 SFF](#generation-one-hp-prodesk-600-g3-sff)
- [Generation Two: Lenovo ThinkPad T480](#generation-two-lenovo-thinkpad-t480)
- [Proxmox VE and guest systems](#proxmox-ve-and-guest-systems)
- [Current network architecture](#current-network-architecture)
- [LinkStack: from public request to profile](#linkstack-from-public-request-to-profile)
- [Docker infrastructure overview](#docker-infrastructure-overview)
- [Docker Media Server: detailed documentation](#docker-media-server-detailed-documentation)
- [Current Docker applications](#current-docker-applications)
- [Media clients across my devices](#media-clients-across-my-devices)
- [Intel Quick Sync and hardware acceleration](#intel-quick-sync-and-hardware-acceleration)
- [Remote access and security](#remote-access-and-security)
- [Current, historical, retired, and planned services](#current-historical-retired-and-planned-services)
- [Project repositories and learning resources](#project-repositories-and-learning-resources)
- [Looking ahead](#looking-ahead)

## My homelab journey

I started building my homelab around **July 2025**, using second-hand hardware. I wanted to block unwanted ads across my network, host a personal media server, create a NAS and shared file space, and have a place to try self-hosted applications. More than anything, I wanted a practical way to learn server administration.

The project has changed as I experimented, ran into real-world limitations, and learned how the pieces fit together. I began with a larger desktop and several separate services. Today, I use a smaller laptop as a Proxmox host and consolidate applications in a Docker LXC. This is a personal learning environment, not a commercial or enterprise deployment.

## Generation One: HP ProDesk 600 G3 SFF

My first setup was built around a used **HP ProDesk 600 G3 SFF**. This is a historical configuration, not the current host.

| Component | Historical specification |
|---|---|
| Computer | HP ProDesk 600 G3 SFF |
| Processor | Intel Core i5; exact model not recorded |
| Memory | 32 GB DDR4-2400 |
| Primary SSD | ADATA SU650, 240 GB |

Other storage devices in the first-generation homelab's history:

- Seagate Barracuda Q5 SSD, 2 TB
- Crucial P310 SSD, 1 TB
- Seagate Backup Plus Slim, 2 TB
- WD Black SN770, 2 TB
- WD Black SN850X, 4 TB

These are historical devices and **are not a description of storage installed in my ThinkPad T480**.

### The original software environment

Proxmox VE provided the virtualization platform. The services I explored included:

| Area | Historical components and roles |
|---|---|
| DNS and network access | AdGuard Home filtered DNS; Nginx Proxy Manager provided reverse-proxy routing; Cloudflared was part of my tunnel experiments; Tailscale was my attempt at private remote access. Dynu also appeared in my early network-tool inventory. |
| Storage and photos | TrueNAS provided NAS and storage-pool features. Immich organized and backed up photos and videos. |
| Media management and playback | Jellyfin provided media playback. Radarr, Sonarr, Prowlarr, Bazarr, and Configarr were part of the media-management experiments. |
| Downloads and subtitles | qBittorrent handled BitTorrent downloads; NZBGeek was an indexer; OpenSubtitles provided subtitle discovery. |

### What I learned from the first generation

- **DNS takes careful configuration.** I initially configured too many upstream DNS servers in AdGuard Home and had to learn how DNS queries are forwarded and troubleshot.
- **Remote access has several distinct parts.** I was learning the difference between a reverse proxy, a Cloudflare Tunnel, and a private mesh VPN. Nginx Proxy Manager, Cloudflared, and Tailscale each solve different connectivity problems; getting them to work together requires understanding the network path and access model. My early configuration was experimental, and I was still learning.
- **Storage integration crosses system boundaries.** Getting applications in separate environments to use TrueNAS storage involved mounts, paths, and permissions. That taught me to plan how storage is exposed to each service.
- **Pools and media affect storage decisions.** I used SSDs in a pool with two USB sticks for cache and logs. I learned to think about pool design, SSD endurance, and how storage gets allocated rather than assuming any collection of disks is an ideal NAS.
- **Media automation is a system, not a single app.** I had to connect download clients, indexers, media managers, subtitles, and library paths. That made consistent paths and clear service responsibilities much more important.
- **Power and scale matter at home.** I considered the cost of running a full desktop around the clock. That pushed me to dismantle the original server and look for a smaller, simpler platform.

These were useful learning experiences, not wasted effort. They helped me choose what to simplify and what to explore next.

## Generation Two: Lenovo ThinkPad T480

The **Lenovo ThinkPad T480 is my current physical homelab host**. Reusing available hardware gives me a smaller footprint and a lower-power platform, while still letting me learn Proxmox VE, Linux, Docker, and service management.

| Component | Current specification |
|---|---|
| Device | Lenovo ThinkPad T480 |
| CPU | Intel Core i5-8350U |
| Graphics | Intel UHD Graphics 620 |
| Memory | 16 GB DDR4-2400 |
| Physical storage | One 2 TB NVMe SSD |

**Storage clarification:** a filesystem or partition view that showed approximately 95.94 GB describes an allocation at that layer, not the physical SSD capacity. The machine has one physical 2 TB NVMe SSD. The additional drives listed under Generation One do not describe the ThinkPad.

Moving to the T480 let me simplify the hardware and consolidate services through virtualization, without giving up the ability to experiment.

## Proxmox VE and guest systems

[Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment/overview) is the hypervisor on the ThinkPad. A hypervisor allocates a physical machine's CPU, memory, storage, and devices to isolated guest systems, so different responsibilities can run separately on one host.

Proxmox supports both **virtual machines (VMs)** and **Linux containers (LXCs)**. A VM runs its own operating-system kernel in virtualized hardware. An LXC isolates Linux processes while sharing the host's Linux kernel, so it is generally lighter than a VM. I use separate guests to keep services with different roles and resource needs apart.

| Guest | ID | Purpose | Configuration |
|---|---:|---|---|
| AdGuard Home | 100 | Network-wide DNS filtering | 2 CPUs, 1.75 GB RAM, 512 MB swap, 5.82 GB boot disk; `192.168.0.111` |
| Docker | 101 | Host for containerized applications and Tailscale Funnel | Debian 13 LXC, 6 CPUs, 8 GB RAM, 512 MB swap, 50 GB root disk; `192.168.0.192` |
| LinkStack | 102 | Personal link page, served internally over HTTP on port 80 | Debian 13 LXC; `192.168.0.11`; resource details are not confirmed |

The Debian 13 LXC is the Docker host. Docker Engine runs application containers there, and Docker Compose describes and manages groups of related containers. LinkStack is a separate Proxmox guest, not a Docker container. Tailscale Funnel runs in the Docker LXC (guest 101) and forwards its configured public HTTPS endpoint to LinkStack's internal HTTP service. Proxmox provides and manages both guests; Funnel is a Tailscale service running inside guest 101, not a Proxmox feature, subnet router, or exit node.

## Current network architecture

The easiest way to read this network is as two separate paths. For my authorized devices, Tailscale provides private connectivity, and AdGuard Home handles DNS filtering. Public visitors take a different path: Tailscale Funnel runs in Docker guest 101 and makes LinkStack reachable at the configured [HTTPS endpoint](https://docker.tailecf1e4.ts.net/) on port 443, then forwards requests to guest 102 at `192.168.0.11:80` over the home network. I tested the public endpoint and confirmed that it is working. Funnel does not provide application-level authentication, so LinkStack's admin credentials, registration settings, and updates remain important. For more on the Tailscale setup, see the [Tailscale project](https://github.com/eddycak37/Tailscale). The next section includes the specific private addresses needed to explain this route; other private endpoints and credentials are not included.

```mermaid
flowchart TD
  Devices[Authorized devices]
  Visitors[Public visitors]
  Tailnet[Tailscale private remote access]
  Proxmox[Proxmox VE on ThinkPad T480<br/>192.168.0.116]
  AdGuard[AdGuard Home<br/>Guest 100<br/>192.168.0.111]
  DockerLXC[Debian 13 Docker LXC<br/>Guest 101<br/>192.168.0.192<br/>Tailscale 100.115.208.74]
  Funnel[Tailscale Funnel<br/>docker.tailecf1e4.ts.net<br/>public HTTPS port 443]
  LinkStack[LinkStack on Apache2<br/>Guest 102<br/>192.168.0.11:80]
  Engine[Docker Engine]
  Compose[Docker Compose]
  Apps[Media, photo, and file services]

  Devices -->|DNS queries| AdGuard
  Devices --> Tailnet
  Visitors -->|HTTPS port 443| Funnel
  Funnel -->|forwards to HTTP port 80| LinkStack
  Tailnet -. private access .-> AdGuard
  Tailnet -. private access .-> DockerLXC
  Tailnet -. private access .-> LinkStack
  Proxmox --> AdGuard
  Proxmox --> DockerLXC
  Proxmox --> LinkStack
  DockerLXC -. runs .-> Funnel
  DockerLXC --> Engine --> Compose --> Apps
```

The diagram shows roles and relationships rather than a full network map. It does not imply that every service is exposed publicly or that every possible integration is enabled. The Proxmox, AdGuard Home, Docker, and LinkStack IPs shown here are private LAN addresses; the `100.115.208.74` address is the Docker guest's Tailscale address.

## LinkStack: from public request to profile

I use LinkStack to give visitors one public place to find my profile and links. It also gives me a practical way to learn how a web application fits into the homelab: the application lives in its own guest, while Tailscale Funnel provides the public HTTPS entry point. LinkStack is separate from the Docker media stack, so the public profile app does not need to be added to that stack's Compose services.

### Why LinkStack has its own LXC

Proxmox runs LinkStack in guest 102, a Debian 13 LXC, rather than as a container in the Docker LXC (guest 101). Keeping it in a separate guest gives the profile service a distinct role and lets the media stack and profile app be managed independently. Funnel runs in guest 101 and forwards the configured web traffic to LinkStack in guest 102. This is a useful operational separation, not a claim that the guests use separate physical machines or that an LXC alone guarantees application security.

### Follow a visitor's request

Here is the complete path, from the public URL to the page:

1. A visitor opens the [public LinkStack profile](https://docker.tailecf1e4.ts.net/@eddycak37) using HTTPS. The public hostname is `docker.tailecf1e4.ts.net`, which is also the Docker guest's MagicDNS name.
2. Tailscale Funnel, running in Docker guest 101, accepts the public HTTPS request on port 443. The Docker guest's LAN address is `192.168.0.192`, and its Tailscale address is `100.115.208.74`.
3. Funnel forwards the request over the LAN using HTTP to `192.168.0.11:80`, the LinkStack service in guest 102. TLS ends at the Funnel entry point; this configured hop to LinkStack is HTTP.
4. Apache2 in guest 102 serves LinkStack from `/var/www/html/linkstack`.
5. LinkStack handles the application route `/@eddycak37` and returns the profile page.

| System | Role in this request path | Address or setting |
|---|---|---|
| Proxmox VE on the ThinkPad T480 | Runs and manages the homelab guests | `192.168.0.116` |
| AdGuard Home, guest 100 | Provides DNS filtering for the home network | `192.168.0.111` |
| Docker, guest 101 | Runs Tailscale Funnel and the Docker application stack | LAN `192.168.0.192`; Tailscale `100.115.208.74`; MagicDNS `docker.tailecf1e4.ts.net` |
| LinkStack, guest 102 | Serves the profile application through Apache2 | `192.168.0.11:80`; document root `/var/www/html/linkstack` |
| Public profile | Visitor-facing HTTPS page | `https://docker.tailecf1e4.ts.net/@eddycak37` |

These are the current documented addresses for this route. The LAN addresses are private network addresses; they are not the public endpoint. Funnel makes the configured HTTPS service reachable without making guest 102 itself directly public. Funnel does not add LinkStack application authentication, so its admin credentials, registration settings, and updates still matter.

### Help LinkStack recognize the original HTTPS request

Funnel terminates HTTPS before forwarding the request to Apache2 over HTTP. That means the connection Apache2 receives is HTTP even though the visitor used HTTPS. The application needs the original request details from the proxy to generate the right external URLs and serve assets securely.

The LinkStack app is configured for production with `APP_ENV=production`, `APP_DEBUG=false`, and `APP_URL=https://docker.tailecf1e4.ts.net`. Laravel must trust the forwarding proxy at `192.168.0.192` and use the forwarded client address, host, port, and scheme information (`X-Forwarded-For`, `Host`/`X-Forwarded-Host`, `X-Forwarded-Port`, and `X-Forwarded-Proto`). In particular, recognizing the original HTTPS scheme helps the app generate HTTPS asset URLs instead of treating the visitor's request as plain HTTP. Trust the known proxy address rather than treating arbitrary forwarders as trusted.

After changing LinkStack's environment or proxy configuration, clear and rebuild Laravel's cached configuration from the application directory:

```sh
cd /var/www/html/linkstack
php artisan optimize:clear
php artisan config:cache
```

### Distinguish a routing issue from a Funnel issue

The public hostname, the path, and the application route are different parts of the request. A working Funnel can deliver a request that LinkStack then rejects because the URL path is not a defined route.

| Request | Observed result | What it tells me |
|---|---:|---|
| `/@eddycak37` | 200 | The documented profile route works. The `@` is part of the LinkStack route. |
| `/eddycak37` | 404 | This is not the profile route; it does not by itself mean Funnel is down. |
| `/` | 200 before root redirect configuration | The root previously returned a page successfully. Do not assume it redirects to the profile unless that redirect is present in the deployed configuration. |

If the public hostname does not respond or Funnel cannot reach its target, check that Funnel is running and that its forwarding target is the LinkStack guest at `192.168.0.11:80`. If the request reaches LinkStack but the profile path returns 404, check the exact application route, including the `@`. If the page loads but assets or generated links use HTTP, check `APP_URL`, Laravel's trusted-proxy address, and the forwarded host, port, and scheme information.

In my final checks, Funnel was enabled and running, the public HTTPS endpoint responded and forwarded to LinkStack, `/@eddycak37` returned 200, and the page generated HTTPS asset URLs with profile content visible. This confirms the request path and application response; it is not a claim of exact visual parity with another page or design.

## Docker infrastructure overview

Docker is the foundation of my self-hosted application environment:

- **Docker Engine** runs applications as containers, isolating their processes and dependencies from one another.
- **Docker Compose** describes related containers and their settings together, making the application stack easier to manage.
- **Persistent configuration and storage** keep application state and files outside a replaceable container.
- **Application networking** lets related containers communicate without publishing every service to the public internet.
- The Docker host is the **Debian 13 LXC (guest 101)** inside Proxmox; the LXC root disk and shared media storage are distinct resources.

The documented directory layout is:

```text
/opt/docker/
├── compose/
│   └── media/
└── config/

/data/media/
├── backups/
├── downloads/
│   ├── movies/
│   ├── tv/
│   └── music/
├── library/
│   ├── movies/
│   ├── tv/
│   └── music/
├── Immich/
└── Media/
    └── Photos/
```

| Location | Purpose |
|---|---|
| `/opt/docker/compose/media/` | Compose definitions for the media project |
| `/opt/docker/config/` | Persistent application settings, databases, and state |
| `/data/media/downloads/` | Download workspace, organized by media type |
| `/data/media/library/` | Organized movie, television, and music libraries |
| `/data/media/Immich/` | Immich-related photo and video storage |
| `/data/media/Media/Photos/` | Photo library storage |
| `/data/media/backups/` | Backup and recovery files |

The Linux `media` account uses **UID/GID 1000**. Consistent user and group IDs help services create and access files with predictable ownership across mounted directories. The detailed repository documents the specific permissions and container mappings; this overview does not include private environment files or credentials.

## Docker Media Server: detailed documentation

The separate **[Docker Media Server repository](https://github.com/eddycak37/Docker-Media-Server)** is the technical reference for the current Docker media and file-sharing environment. It documents installation, application configuration, maintenance, troubleshooting, backups, and recovery. Use it for implementation details rather than duplicating those guides here.

- [Docker Media Server - Main README](https://github.com/eddycak37/Docker-Media-Server)
- [Architecture](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/architecture.md)
- [Docker Installation](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/docker-installation.md)
- [LXC Configuration](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/lxc-configuration.md)
- [Compose Management](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/compose-management.md)
- [Storage and Permissions](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/storage-and-permissions.md)
- [Networking and Tailscale](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/networking-and-tailscale.md)
- [Hardware Acceleration](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/hardware-acceleration.md)
- [Backup and Recovery](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/backup-and-recovery.md)
- [Maintenance](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/maintenance.md)
- [Troubleshooting](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/troubleshooting.md)

## Current Docker applications

These applications are documented as part of the current Docker environment. Their detailed settings and individual guides live in the Docker Media Server repository.

| Function | Applications |
|---|---|
| Media playback | **Jellyfin** streams and organizes the media library; **Navidrome** provides self-hosted music streaming. |
| Requests and media management | **Seerr** provides a request interface; **Radarr** manages movies; **Sonarr** manages television; **Lidarr** manages music; **Bazarr** assists with subtitles. |
| Indexers and downloads | **Prowlarr** manages indexer configuration and synchronization; **qBittorrent** and **SABnzbd** handle downloads; **FlareSolverr** handles challenges for compatible indexer requests. |
| Photos and file access | **Immich** manages personal photos and videos; **Copyparty** provides web-based file access and sharing; **MusicGrabber** supports a music acquisition and management workflow. |

The documented workflow connects the components: Seerr forwards requests to compatible media managers; Prowlarr supplies indexer configuration; download clients retrieve requested items; Radarr, Sonarr, and Lidarr organize media; Jellyfin and Navidrome provide playback; and Bazarr assists with subtitles. Immich and Copyparty serve photo and general file-access needs. This describes the documented roles, not a guarantee that every optional integration is active or fully tested.

## Media clients across my devices

The media files live in my library on the homelab, and Jellyfin serves that library to playback apps on my devices. The app depends on what I use the device for: Finamp is my dedicated music client on iPhone, while the Jellyfin app is what I currently use on the TV and iPad.

| Device | App | How I use it |
|---|---|---|
| iPhone 15 Pro | Finamp | Dedicated mobile music client for my self-hosted Jellyfin music library. |
| Samsung Smart TV | Jellyfin | Jellyfin is installed and provides the TV playback client. My TV model did not offer the usual app in its normal store, so I used the TV's Developer Mode and Apps2Samsung from a computer to install it. |
| iPad | Official Jellyfin app | My current iPad client. I may switch to Moonfin later, but that migration is only a possibility and is not complete. |

For me, Finamp makes my own music collection an option alongside commercial streaming services, rather than relying on those services alone.

This is the playback path at a glance:

```mermaid
flowchart LR
  Library[Self-hosted media library] --> Server[Jellyfin server]
  Server --> Finamp[Finamp]
  Finamp --> iPhone[iPhone 15 Pro]
  Server --> TVApp[Jellyfin app]
  TVApp --> TV[Samsung Smart TV]
  Server --> iPadApp[Official Jellyfin app]
  iPadApp --> iPad[iPad]
  Server -. possible future iPad client .-> Moonfin[Moonfin]
  Moonfin -. possible future use .-> iPad
```

The dashed Moonfin connection is a possible future client choice for the iPad, not the current setup. Jellyfin is the official app I currently use on that iPad; Moonfin is a separate client option, not another name for the official Jellyfin app.

I have also added **Moonfin** and **Moonbase** in my Jellyfin/Seerr environment. The application guides currently available for this overview explain Jellyfin playback and Seerr's movie and television request workflow, but do not document Moonfin or Moonbase's exact technical roles or how they connect to those services. I am leaving Moonbase out of the playback and request paths rather than guessing at an integration.

Seerr's documented role is separate from playback: it accepts movie and television requests and forwards them to Radarr or Sonarr. It is not the app I use to watch or listen to the library.

## Intel Quick Sync and hardware acceleration

The Intel UHD Graphics 620 in the T480 supports **Intel Quick Sync Video (QSV)** and hardware-assisted transcoding for supported formats. Jellyfin can use QSV or VAAPI to offload compatible video processing from the CPU.

On Linux, GPU access is provided through `/dev/dri` device nodes. Docker must pass the required device access to Jellyfin, and the container process needs the appropriate group permissions. When a supported video is transcoded, the GPU can handle supported encoding or processing; software transcoding uses the CPU instead. Direct play does not exercise a transcoder.

In my setup, **H.264 QSV encoding and VAAPI/QSV processing have been verified**. The UHD 620 does **not** provide AV1 hardware decoding or encoding. I am not claiming that HDR tone mapping has been fully tested. See the [Hardware Acceleration guide](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/hardware-acceleration.md) for the actual device and permission setup.

## Remote access and security

I use **Tailscale** for private remote access between authorized devices and homelab services. Separately, the configured Funnel endpoint makes LinkStack publicly reachable; Funnel itself does not provide application-level authentication. That is different from private Tailscale access, and LinkStack's own admin credentials, registration settings, and updates need attention. For a personal homelab, avoiding unnecessary direct exposure of administrative and application interfaces reduces risk.

Good practices I aim to follow as the environment evolves:

- Use strong, unique passwords and enable application authentication.
- Keep the host, containers, and applications updated.
- Keep API keys, passwords, tokens, and `.env` files out of public repositories.
- Restrict administrative interfaces to trusted networks and authorized users.
- Back up important configuration and data, and test recovery rather than relying on unverified backups.

These are recommendations, not a claim that every measure has already been implemented. This overview includes only the specific LAN and Tailscale addresses and MagicDNS name needed to explain the LinkStack request path. It omits credentials, API keys, tokens, account identifiers, and other unnecessary network configuration.

## Current, historical, retired, and planned services

| Component | Status | Context |
|---|---|---|
| Proxmox VE | Current | Virtualization platform on the ThinkPad T480 |
| AdGuard Home | Current | Network-wide DNS filtering |
| Docker Media Server | Current | Docker media and file services in the Debian 13 LXC |
| Tailscale | Current | Private remote access |
| LinkStack | Current | Separate guest, publicly reachable through Tailscale Funnel in the Docker LXC |
| Nextcloud | Retired | Earlier personal cloud and file-sync project; replaced by Copyparty for current file access |
| TrueNAS | Historical | Used during the HP ProDesk generation |
| Mealie | Previously installed and removed; planned | I plan to deploy it through Docker |

Other plans include improving service automation, strengthening backup and recovery procedures, exploring additional self-hosted applications, and considering dedicated mini-PC hardware in the future. These are plans, not completed changes.

## Project repositories and learning resources

These repositories provide the next level of detail for each part of the journey:

| Repository | Purpose |
|---|---|
| [Homelab Journey](https://github.com/eddycak37/Homelab-Journey) | This overview, the history, and the learning journey. |
| [Proxmox VE](https://github.com/eddycak37/Proxmox-VE) | My Proxmox installation and configuration notes. |
| [AdGuard Home](https://github.com/eddycak37/Adguard-Home) | My DNS filtering installation and configuration notes. |
| [Tailscale](https://github.com/eddycak37/Tailscale) | My private remote-access setup and learning notes. |
| [Docker Media Server](https://github.com/eddycak37/Docker-Media-Server) | Detailed documentation for the current Docker environment and media services. |
| [Nextcloud](https://github.com/eddycak37/Nextcloud) | Historical documentation for my earlier personal cloud project. |
| [Mealie](https://github.com/eddycak37/Mealie) | The project for a future Mealie deployment; it is not part of the current stack. |

### Official documentation

- [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/)
- [Docker documentation](https://docs.docker.com/) and [Docker Compose documentation](https://docs.docker.com/compose/)
- [AdGuard Home documentation](https://github.com/AdguardTeam/AdGuardHome/wiki)
- [Tailscale documentation](https://tailscale.com/kb/)
- [Jellyfin documentation](https://jellyfin.org/docs/)

## Looking ahead

My homelab is still an evolving learning environment. I continue to experiment, troubleshoot, simplify where needed, and document what I learn along the way. Thanks for exploring the project; the linked repositories are there if you want to follow a particular technology or see the detailed configuration.
