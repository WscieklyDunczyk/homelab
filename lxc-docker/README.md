# Kontener LXC z Dockerem i Tailscale

Wspólne przygotowanie dla każdej usługi w Dockerze ([Pi-hole](../pihole/README.md), [monitoring](../monitoring/README.md)). Dla każdej roli tworzę osobny kontener LXC.

## 1. Utworzenie kontenera

- Kontener **CT**, hostname `<rola>`
- `Unprivileged container` zaznaczone
- Template `debian-12-standard`
- IPv4/CIDR `192.168.1.<x>/24`, brama `192.168.1.1`

> Po utworzeniu w **Options → Features** zaznaczam jeszcze `Nesting` i `Keyctl`, bez nich Docker nie działa w kontenerze LXC.

## 2. Docker

```bash
curl -fsSL https://get.docker.com | sh
```

> Skrypt dodaje repozytorium Dockera, instaluje pakiety, włącza usługę i ustawia jej start po restarcie.

Katalogi na dane usług i pliki compose:

```bash
mkdir -p /opt/appdata/<usługa> /opt/docker-compose/<rola>
chown -R 1000:1000 /opt/appdata /opt/docker-compose
chmod -R 750 /opt/appdata /opt/docker-compose
```

## 3. Tailscale: dostęp do urządzenia TUN

Tailscale tworzy wirtualny interfejs sieciowy, przez który idzie ruch WireGuard, a do tego potrzebny jest sterownik TUN z jądra. Kontener LXC nie ma własnego jądra, dzieli je z hostem Proxmox, więc dostęp do `/dev/net/tun` trzeba mu nadać ręcznie. Na hoście:

```bash
nano /etc/pve/lxc/<VMID>.conf
```

Na końcu pliku dopisuję:

```
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net dev/net none bind,create=dir
```

i restartuję kontener.

## 4. Instalacja Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up --auth-key=<klucz z login.tailscale.com/admin/settings/keys> --hostname=<rola>
```

> [!IMPORTANT]
> W panelu Tailscale wyłączam dla serwerów wygasanie klucza (**Disable key expiry**), inaczej po kilku miesiącach kontener wypada z tailnetu.
