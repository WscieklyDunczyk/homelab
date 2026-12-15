# Monitoring (Uptime Kuma)

Uptime Kuma sprawdza, czy hosty i usługi homelaba odpowiadają, i pokazuje historię dostępności. Działa w Dockerze w kontenerze LXC `monitoring` (`192.168.1.23`), a przez Tailscale jest dostępny pod `https://monitoring.<tailnet>.ts.net`.

<p align="center">
  <a href="../img/uptime_kuma.png"><img src="../img/uptime_kuma.png" width="760" alt="Uptime Kuma: monitor hosta Mimir"></a><br>
  <sub><b>Uptime Kuma</b>: monitor typu Ping dla hosta Proxmox <code>mimir</code>, sprawdzanie co 60 sekund</sub>
</p>

## Co monitoruję

| Typ monitora | Co sprawdza |
|---|---|
| Ping | hosty Proxmox (`mimir`, `hel`) i kontenery LXC, np. Pi-hole |
| Port TCP | czy usługa w kontenerze przyjmuje połączenia na swoim porcie |

Ping mówi tylko, że maszyna żyje. Port TCP wykrywa sytuację, w której kontener działa, ale sama usługa w nim padła.

## Uruchomienie

Kontener, Docker i Tailscale przygotowuję według [wspólnego schematu](../lxc-docker/README.md). Potem katalogi:

```bash
mkdir -p /opt/appdata/uptime-kuma /opt/docker-compose/monitoring
chown -R 1000:1000 /opt/appdata /opt/docker-compose
```

Przesyłam [`docker-compose.yml`](docker-compose.yml) ze swojego komputera i uruchamiam:

```bash
scp docker-compose.yml <użytkownik>@<IP_KONTENERA>:/opt/docker-compose/monitoring/
cd /opt/docker-compose/monitoring && docker compose up -d
```

Panel jest pod `http://<IP_KONTENERA>:3001`. Przy pierwszym wejściu zakładam konto administratora i dodaję monitory.

Dostęp przez Tailscale po HTTPS:

```bash
tailscale serve --bg http://127.0.0.1:3001
```
