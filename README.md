# 📁 Homelab

![Proxmox](https://img.shields.io/badge/Hypervisor-Proxmox_VE-orange?style=for-the-badge&logo=proxmox&logoColor=white)
![Status](https://img.shields.io/badge/Status-v3.0_Learning_Phase-blue?style=for-the-badge)
![Docker](https://img.shields.io/badge/Konteneryzacja-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Tailscale](https://img.shields.io/badge/VPN-Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white)
![Debian](https://img.shields.io/badge/OS-Debian_12-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Windows Server](https://img.shields.io/badge/Lab-Windows_Server_2022-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Pi-hole](https://img.shields.io/badge/DNS-Pi--hole-96060C?style=for-the-badge&logo=pihole&logoColor=white)

Dokumentacja mojego domowego laboratorium opartego na dwóch niezależnych jednostkach PC. Projekt jest poligonem doświadczalnym dla technologii wirtualizacji, konteneryzacji oraz administracji systemami Windows/Linux.

---

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="img/hel_homepage.png"><img src="img/hel_homepage.png" alt="Panel Proxmox VE na hoście Hel"></a><br>
      <sub><b>Proxmox VE (Hel)</b>: kontenery LXC i maszyny labu Windows</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="img/pihole_homepage.png"><img src="img/pihole_homepage.png" alt="Panel Pi-hole"></a><br>
      <sub><b>Pi-hole</b>: DNS z blokowaniem reklam dla sieci Tailscale</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="img/ad_uzytkownicy.png"><img src="img/ad_uzytkownicy.png" alt="Użytkownicy w Active Directory"></a><br>
      <sub><b>Active Directory</b>: OU według działów w domenie <code>corp.lab</code></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="img/repadmin.png"><img src="img/repadmin.png" alt="Wynik repadmin /replsummary"></a><br>
      <sub><b>Replikacja AD</b>: DC01 ↔ DC02 bez błędów</sub>
    </td>
  </tr>
</table>

<p align="center"><sub>Więcej zrzutów z labu Windows (DHCP, Server Core, logowanie domenowe) w <a href="windows-lab/README.md">windows-lab</a>.</sub></p>

## 📑 Spis treści

- [🎯 Cel](#-cel)
- [🖥️ Specyfikacja](#-specyfikacja)
- [🏗️ Architektura usług](#-architektura-usług)
- [🗂️ Szablony usług Docker](#-szablony-usług-docker)
- [🌐 Adresacja IP](#-adresacja-ip)
- [🔗 Dostęp zdalny (Tailscale)](#-dostęp-zdalny-tailscale)
- [🚧 Roadmap](#-roadmap)

## 🎯 Cel

Homelab to moje główne miejsce nauki administracji IT: wirtualizacji, sieci, Linuksa oraz Windows Server i Active Directory. Każdą usługę stawiam od zera i dokumentuję tak, żeby dało się ją odtworzyć na czystym sprzęcie, razem z wyjaśnieniem, dlaczego coś jest skonfigurowane tak, a nie inaczej.

Drugim celem jest kontrola nad własnymi danymi i bezpieczeństwo: usługi działają lokalnie, a dostęp z zewnątrz jest możliwy wyłącznie przez VPN (Tailscale), bez otwierania portów na routerze.

## 🖥️ Specyfikacja
| Host | Rola | CPU | RAM |
| :--- | :--- | :--- | :--- |
| **Mimir** | Główny serwer | i5-11400 | 16GB |
| **Hel** | Środowisko testowe i Windows Server | i5-6500T | 32GB |

## 🏗️ Architektura usług

Każda usługa (lub grupa powiązanych usług) działa w osobnym kontenerze LXC albo maszynie wirtualnej w środowisku Proxmox VE (PVE):

1. **LXC "pihole"** – Pi-hole, lokalny serwer DNS + blokowanie reklam. [instrukcja](pihole/README.md)
2. **LXC "monitoring"** – Uptime Kuma (monitorowanie kontenerów LXC i samego serwera Proxmox). [instrukcja](monitoring/README.md)
3. **Laboratorium Windows (Hel)** – izolowana sieć `vmbr1` (bez fizycznego portu) z NAT do sieci domowej. Domena `corp.lab` z dwoma kontrolerami domeny i replikacją AD: `DC01` (Windows Server 2022 z GUI; AD DS, DNS, DHCP) i `DC02` (Windows Server Core). Stacja Windows 11 `SPR-PC01` dołączona do domeny. [instrukcja](windows-lab/README.md)
4. **LXC samba** – serwer plików w sieci lokalnej i przez Tailscale, dane na puli ZFS. [instrukcja](samba/README.md)
5. **LXC homepage** – pulpit nawigacyjny homelaba z odnośnikami do każdej usługi.
6. **Kopie zapasowe** – automatyczny vzdump kontenerów LXC na osobny dysk. [opis](backup/README.md)

## 🗂️ Szablony usług Docker

1. `pihole/docker-compose.yml` – Pi-hole (DNS + blokowanie reklam).
2. `monitoring/docker-compose.yml` – Uptime Kuma.

## 🌐 Adresacja IP

Sieć domowa: `192.168.1.0/24`. Kontenery LXC dostają statyczne adresy w kolejności wdrażania:

| Host/LXC | Adres IP |
|---|---|
| Host proxmox(mimir) | `192.168.1.20` |
| LXC pihole | `192.168.1.21` |
| LXC monitoring | `192.168.1.23` |
| Host proxmox(hel) | `192.168.1.30` |
| Sieć labu Windows (`vmbr1` na Helu) | `10.10.10.0/24`, brama/NAT `10.10.10.1` |
| VM DC01 (Windows Server 2022) | `10.10.10.10` |
| VM DC02 (Windows Server Core) | w sieci `10.10.10.0/24` |
| Stacja SPR-PC01 | z DHCP na DC01 (pula `10.10.10.100–200`) |
| LXC samba | `192.168.1.36` |
| LXC homepage | `192.168.1.43` |
| VM wazuh (planowane) | `192.168.1.44` |

## 🔗 Dostęp zdalny (Tailscale)

Tailscale jest zainstalowany osobno w każdym LXC. Dostęp do usług mają tylko urządzenia w mojej sieci Tailscale, więc żadna usługa nie jest wystawiona do internetu.

### HTTPS po nazwach (`tailscale serve`)

Każdy kontener wystawia swoje usługi przez `tailscale serve`. Tailscale sam pobiera i odnawia certyfikat Let's Encrypt dla nazwy `<węzeł>.<tailnet>.ts.net`, więc usługi działają po HTTPS bez reverse proxy i bez otwierania portów na routerze. To nie jest Funnel: adresy działają tylko w tailnecie.

| Adres | Usługa |
|---|---|
| `https://pihole.<tailnet>.ts.net/admin` | Pi-hole |
| `https://monitoring.<tailnet>.ts.net` | Uptime Kuma |
| `https://mimir.<tailnet>.ts.net`, `https://hel.<tailnet>.ts.net` | panele Proxmoxa |

```bash
tailscale serve --bg http://127.0.0.1:3001                   # Uptime Kuma na 443
tailscale serve --bg --https=<port> http://127.0.0.1:<port>  # usługa na własnym porcie
tailscale serve --bg https+insecure://127.0.0.1:8006         # Proxmox (ma własny certyfikat self-signed)
tailscale serve status
```

> Wymaga włączenia **HTTPS Certificates** w panelu Tailscale (zakładka DNS). Konfiguracja jest trwała i przeżywa restart.

## 🚧 Roadmap

- [x] Dokumentacja LXC samba
- [ ] Dokumentacja LXC homepage
- [x] Izolowana sieć labu Windows z NAT (`vmbr1`)
- [x] Promocja DC01 do kontrolera domeny `corp.lab` (AD DS, DNS, DHCP)
- [x] Drugi kontroler domeny `DC02` (Server Core) z replikacją AD
- [x] Klient Windows 11 (`SPR-PC01`) dołączony do domeny
- [ ] Wazuh: zdarzenia bezpieczeństwa z LXC i DC01
- [x] Automatyzacja backupów kontenerów na Mimirze (vzdump co niedzielę 03:00, LXC 100–102, osobny dysk SSD, 5 ostatnich kopii). [opis](backup/README.md)
- [ ] Backupy na Helu
