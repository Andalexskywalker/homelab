# Homelab: an old laptop as a personal server

I turned an old laptop into a small server at home. It is a learning project and a place to experiment, not a production service.

## Setup

| Layer | What I use |
|---|---|
| Hardware | An old laptop |
| OS | Linux Mint (Cinnamon), replacing Windows |
| Server UI | CasaOS |
| Containers | Docker, managed with Portainer |
| Remote access | Cloudflare Tunnel on my own domain, protected by a one-time code sent to my email |
| Administration | SSH from my home network |

```mermaid
graph LR
    Outside([Browser outside home]) --> CF[Cloudflare<br/>email one-time code]
    CF -- tunnel --> Server[Old laptop<br/>CasaOS and Portainer]
    PC([PC at home]) -- SSH --> Server
```

![Cloudflare Access page asking for an email before sending a one-time login code](docs/cloudflare-access.png)

![CasaOS dashboard with system status, storage and installed apps](docs/casaos.png)

## What runs on it

Portainer, the Cloudflare Tunnel connector, a PostgreSQL database and the frontend and backend containers of an AI-built app (praiafinder). The screenshot was taken right after boot, with the containers already up.

![Terminal showing the kernel version, uptime and the running Docker containers](docs/containers.png)

![Portainer container list with all containers running](docs/portainer.png)

## Choices

- **Tunnel with an access code:** CasaOS and Portainer are reachable from outside only after a code sent to my email.
- **SSH only on the home network:** I have not needed SSH from outside, so I have not exposed it.
- **Terminal over web UI:** day to day I manage the server over SSH, because it is quicker for me than going through CasaOS.

## Problems I ran into

- **Installing Linux:** replacing Windows did not work at first. As far as I remember, the problem was with the installation image.
- **The laptop suspending:** it kept suspending, which took the server offline. I changed its configuration so it stays on with the lid closed, as part of the script that starts CasaOS automatically.

## Current state and limitations

- The laptop is not always on, to save electricity, so I do not host my portfolio site there.
- No backups, firewall hardening or SSH key authentication yet.

## Next steps (planned, not done)

- SSH key authentication.
- Firewall rules with `ufw`.
- A simple backup.

## Use of AI

I asked an AI assistant for a step-by-step tutorial and followed it to set up the server. This README was also drafted with AI assistance from my description.
