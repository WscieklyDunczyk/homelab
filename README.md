
# 📁 Homelab

![Proxmox](https://img.shields.io/badge/Hypervisor-Proxmox_VE-orange?style=for-the-badge&logo=proxmox&logoColor=white)
![Status](https://img.shields.io/badge/Status-v3.0_Learning_Phase-blue?style=for-the-badge)
![Docker](https://img.shields.io/badge/Konteneryzacja-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Tailscale](https://img.shields.io/badge/VPN-Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white)
![Debian](https://img.shields.io/badge/OS-Debian_12-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Jellyfin](https://img.shields.io/badge/Media-Jellyfin-00A4DC?style=for-the-badge&logo=jellyfin&logoColor=white)
![Pi-hole](https://img.shields.io/badge/DNS-Pi--hole-96060C?style=for-the-badge&logo=pihole&logoColor=white)

Dokumentacja mojego domowego laboratorium opartego na dwóch niezależnych jednostkach PC. Projekt jest poligonem doświadczalnym dla technologii wirtualizacji, konteneryzacji oraz administracji systemami Windows/Linux.

---

| | |
|:---:|:---:|
| [![Homepage](img/homepage.png)](img/homepage.png)<br>**Homepage** | [![PVE-Hel](img/hel_homepage.png)](img/hel_homepage.png)<br>**Proxmox (Hel)** |
| [![Pi-hole](img/pihole_homepage.png)](img/pihole_homepage.png)<br>**Pi-hole** | [![Jellyfin](img/jellyfin_titlepage.png)](img/jellyfin_titlepage.png)<br>**Jellyfin** |
| [![Sonarr](img/sonarr.png)](img/sonarr.png)<br>**Sonarr** | [![Uptime Kuma](img/uptime_kuma.png)](img/uptime_kuma.png)<br>**Uptime Kuma** |

## 📑 Spis treści

- [🎯 Cel i geneza](#-cel-i-geneza)
- [🖥️ Specyfikacja](#-specyfikacja)
- [🏗️ Architektura usług](#-architektura-usług)
- [🗂️ Szablony usług Docker](#-szablony-usług-docker)
- [🌐 Adresacja IP](#-adresacja-ip)
- [🔗 Dostęp zdalny (Tailscale)](#-dostęp-zdalny-tailscale)
- [🚧 Roadmap](#-roadmap)
## 🎯 Cel i geneza
Celem projektu i to dlaczego w ogóle to zacząłem robić jest nauka i zgłębianie mojego zainteresowania. Równie ważnym powodem dla mnie jest przekonanie że w obecnych czasach dominuje model subskrypcyjny na praktycznie każde usługi w internecie czy dostęp do mediów co skutkuje tym że nie posiadamy niczego na wyłączność. Innym powodem jest zadbanie o prywatność i zabezpieczeniu swoich danych.

## 🖥️ Specyfikacja
| Host | Rola | CPU | RAM |
| :--- | :--- | :--- | :--- |
| **Mimir** | Główny serwer | i5-11400 | 16GB |
| **Hel** | Środowisko testowe i Windows Server | i5-6500T | 32GB |

## 🏗️ Architektura usług

Każda usługa (grupa usług jeżeli są powiązane ze sobą) żyje w osobnym kontenerze LXC lub maszynie wirtualnej na wirtualnym środowisku Proxmox (PVE):

1. **LXC "pihole"** – Pi-hole, lokalny serwer DNS + blokowanie reklam. [instrukcja](pihole/README.md)
2. **LXC "monitoring"** – Uptime Kuma (monitorowanie kontenerów LXC i samego serwera Proxmox). [instrukcja](monitoring/README.md)
3. **LXC "media"** – Jellyfin + Gluetun + Transmission + Prowlarr + Sonarr + Radarr + Bazarr (napisy), wszystko razem w jednym kontenerze. [instrukcja](media/README.md)
4. **Laboratorium Windows (Hel)** – izolowana sieć `vmbr1` (bez fizycznego portu) z NAT do sieci domowej. VM `DC01`: Windows Server 2022 Standard (wersja ewaluacyjna), przygotowywana jako kontroler domeny `corp.lab` (AD DS, DNS, DHCP). Klient Windows 11 w planach. [instrukcja](windows-lab/README.md)
5. **LXC samba** - Prosty kontener, którego zadaniem jest serwowanie plików przez sieć. [instrukcja](samba/README.md)
6. **LXC homepage** - Pulpit nawigacyjny homelaba, zawiera odnośniki do każdej usługi

## 🗂️ Szablony usług Docker

1. `pihole/docker-compose.yml` – Pi-hole (DNS + blokowanie reklam).
2. `monitoring/docker-compose.yml` – Uptime Kuma.
3. `media/docker-compose.yml` – Gluetun + Transmission + Prowlarr + Sonarr + Radarr + Bazarr + Jellyfin.
4. `media/.env.example` – Szablon zmiennych środowiskowych dla sieci VPN.


## 🌐 Adresacja IP

Sieć domowa: `192.168.1.0/24`. Kontenery LXC dostają statyczne adresy w kolejności wdrażania:

| Host/LXC | Adres IP |
|---|---|
| Host proxmox(mimir) | `192.168.1.20` |
| LXC pihole | `192.168.1.21` |
| LXC media | `192.168.1.22` |
| LXC monitoring | `192.168.1.23` |
| Host proxmox(hel) | `192.168.1.30` |
| Sieć labu Windows (`vmbr1` na Helu) | `10.10.10.0/24`, brama/NAT `10.10.10.1` |
| VM DC01 (Windows Server 2022) | `10.10.10.10` |
| LXC samba | `192.168.1.36` |
| LXC homepage | `192.168.1.43` |
| VM wazuh (planowane) | `192.168.1.44` |

## 🔗 Dostęp zdalny (Tailscale)

Tailscale zainstalowany osobno w każdym LXC. Dostęp do nich mają tylko urządzenia znajdujące się w sieci Tailscale. Dzięki temu sieć domowa jest bezpieczna i nie potrzeba wystawiać żadnej usługi do internetu.

### HTTPS po nazwach (`tailscale serve`)

Każdy kontener wystawia swoje usługi przez `tailscale serve`. Tailscale sam pobiera i odnawia certyfikat Let's Encrypt dla nazwy `<węzeł>.<tailnet>.ts.net`, więc usługi działają po HTTPS bez reverse proxy i bez otwierania portów na routerze. To nie jest Funnel: adresy działają tylko w tailnecie.

| Adres | Usługa |
|---|---|
| `https://pihole.<tailnet>.ts.net/admin` | Pi-hole |
| `https://monitoring.<tailnet>.ts.net` | Uptime Kuma |
| `https://media.<tailnet>.ts.net` | Jellyfin |
| `https://media.<tailnet>.ts.net:8989` / `:7878` / `:9696` / `:6767` / `:9091` | Sonarr / Radarr / Prowlarr / Bazarr / Transmission |
| `https://mimir.<tailnet>.ts.net`, `https://hel.<tailnet>.ts.net` | panele Proxmoxa |

```bash
tailscale serve --bg http://127.0.0.1:8096                 # Jellyfin na 443
tailscale serve --bg --https=8989 http://127.0.0.1:8989    # usługa na własnym porcie
tailscale serve --bg https+insecure://127.0.0.1:8006       # Proxmox (ma własny certyfikat self-signed)
tailscale serve status
```

> Wymaga włączenia **HTTPS Certificates** w panelu Tailscale (zakładka DNS). Konfiguracja jest trwała i przeżywa restart.

## 🚧 Roadmap

- [x] Dokumentacja LXC samba
- [ ] Dokumentacja LXC homepage
- [x] Izolowana sieć labu Windows z NAT (`vmbr1`)
- [ ] Promocja DC01 do kontrolera domeny `corp.lab` (AD DS, DNS, DHCP)
- [ ] Klient Windows 11 dołączony do domeny
- [ ] Wazuh: zdarzenia bezpieczeństwa z LXC i DC01
- [x] Automatyzacja backupów kontenerów na Mimirze (vzdump co niedzielę 03:00, LXC 100–102, osobny dysk SSD, 5 ostatnich kopii)
- [ ] Backupy na Helu
