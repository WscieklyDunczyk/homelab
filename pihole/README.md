# Pi-hole

Pi-hole to otwartoźródłowy serwer DNS, który blokuje reklamy i telemetrię na poziomie zapytań DNS (DNS sinkhole). Działa dla każdego urządzenia, które używa go jako serwera DNS: komputerów, telefonów, a nawet telewizorów.

U mnie działa w kontenerze LXC `proxy` (`192.168.1.21`), w Dockerze.

## 🚀 Konfiguracja

### 1. Kontener LXC

Kontener, Docker i Tailscale przygotowuję tak samo jak dla każdej usługi: [Kontener LXC z Dockerem i Tailscale](../lxc-docker/README.md).

### 2. Uruchomienie Pi-hole

Katalog na konfigurację:

```bash
mkdir -p /opt/appdata/pihole/etc-pihole /opt/appdata/pihole/etc-dnsmasq.d
```

Przesyłam [`docker-compose.yml`](docker-compose.yml) ze swojego komputera do kontenera:

```bash
scp docker-compose.yml <użytkownik>@<IP_KONTENERA>:/opt/docker-compose/pihole/
```

i uruchamiam:

```bash
cd /opt/docker-compose/pihole && docker compose up -d
```

Panel jest pod adresem `http://<IP_KONTENERA>/admin`, a przez Tailscale `https://pihole.<tailnet>.ts.net/admin`.

> [!NOTE]
> Przy pierwszym uruchomieniu Pi-hole generuje losowe hasło do panelu. Odczytuję je z logów:
> ```bash
> docker logs pihole 2>&1 | grep -i password
> ```

Upstreamy DNS (Cloudflare `1.1.1.1` i Quad9 `9.9.9.9`) ustawiam w compose zmienną `FTLCONF_dns_upstreams`, więc w panelu są zablokowane do edycji, a konfiguracja jest w jednym miejscu. Obraz ma przypiętą wersję, żeby aktualizacja była moją decyzją, a nie skutkiem restartu.

### 3. DNS w Tailscale

W kontenerze Pi-hole Tailscale działa tak samo jak w pozostałych, bez dodatkowych flag (`accept-dns` zostaje włączone). Pętli DNS nie ma: Pi-hole wysyła zapytania do swoich upstreamów, a nie do resolvera kontenera. Z resolvera kontenera (MagicDNS) korzysta tylko sam system LXC, np. `apt`.

W panelu Tailscale:

- zakładka **DNS** → **Add nameserver** → **Custom**,
- wpisuję adres Tailscale kontenera z Pi-hole,
- jako zapas dodaję Cloudflare `1.1.1.1` i `1.0.0.1`: gdy Pi-hole nie działa, urządzenia nadal mają DNS, tylko bez blokowania reklam,
- włączam **Override DNS servers**.

> [!NOTE]
> Od tej chwili każde urządzenie z włączonym Tailscale wysyła **wszystkie** zapytania DNS do Pi-hole, więc reklamy są blokowane także poza domem. Nazwy `*.ts.net` i certyfikaty HTTPS (`tailscale serve`) obsługuje sam Tailscale, niezależnie od Pi-hole.
