# Laboratorium Windows (Hel)

Izolowane środowisko do nauki administracji Windows Server i Active Directory. Działa na hoście **Hel** (Proxmox VE 9.2).

## Sieć: izolowany bridge z NAT

Lab ma własny wirtualny switch bez fizycznej karty sieciowej. Serwer DHCP z labu nie rozdaje adresów urządzeniom w sieci domowej, a VM-ki i tak mają internet przez NAT na Helu.

```
auto vmbr1
iface vmbr1 inet static
        address 10.10.10.1/24
        bridge-ports none
        bridge-stp off
        bridge-fd 0
        post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
        post-up   iptables -t nat -A POSTROUTING -s '10.10.10.0/24' -o vmbr0 -j MASQUERADE
        post-down iptables -t nat -D POSTROUTING -s '10.10.10.0/24' -o vmbr0 -j MASQUERADE
```

| Linia | Co robi |
|---|---|
| `bridge-ports none` | switch istnieje tylko wewnątrz Hela, z sieci domowej nie ma do niego bezpośredniego dostępu |
| `ip_forward` | Hel przekazuje pakiety z `vmbr1` do `vmbr0` |
| `MASQUERADE` | ruch z 10.10.10.0/24 wychodzi do sieci domowej z adresem Hela |
| `post-down ... -D` | usuwa regułę przy wyłączeniu interfejsu, żeby nie powstawały duplikaty |

Brak linii `gateway`: Hel ma już trasę domyślną na `vmbr0`. Dla VM-ek labu bramą jest `10.10.10.1`.

Weryfikacja na Helu:

```bash
ip -br a show vmbr1                 # 10.10.10.1/24
cat /proc/sys/net/ipv4/ip_forward   # 1
iptables -t nat -S POSTROUTING      # jedna reguła MASQUERADE dla 10.10.10.0/24
```

## Maszyny w labie

| Maszyna | System | Rola |
|---|---|---|
| `DC01` | Windows Server 2022 Standard (Desktop Experience), wersja ewaluacyjna | kontroler domeny, DNS, DHCP |
| `DC02` | Windows Server Core (bez GUI, administracja z konsoli) | drugi kontroler domeny, replikacja AD |
| `SPR-PC01` | Windows 11 | stacja robocza w domenie `corp.lab` |

Drugi kontroler domeny daje nadmiarowość i pozwala ćwiczyć replikację AD. Na `DC02` jest Server Core, żeby uczyć się administracji bez interfejsu graficznego.

<p align="center">
  <a href="../img/dc02_core.png"><img src="../img/dc02_core.png" width="640" alt="DC02: Server Core, menu sconfig"></a><br>
  <sub><b>DC02</b>: Windows Server Core, menu <code>sconfig</code>, komputer w domenie <code>corp.lab</code></sub>
</p>

### VM DC01

| Ustawienie | Wartość |
|---|---|
| Maszyna / BIOS | `q35` / OVMF (UEFI), TPM 2.0 |
| CPU / RAM | 4 rdzenie (`host`) / 4 GB bez ballooningu |
| Dysk | 60 GB qcow2, VirtIO SCSI single, `discard=on`, `iothread=on` |
| Sieć | VirtIO na `vmbr1` |
| IP / brama | `10.10.10.10/24` / `10.10.10.1` |
| Sterowniki | `virtio-win-guest-tools` (NetKVM, Balloon, QEMU Guest Agent) |

## Domena

| Parametr | Wartość |
|---|---|
| Domena / NetBIOS | `corp.lab` / `CORP` |
| Kontrolery domeny | `DC01`, `DC02` |
| DNS na DC | strefa `corp.lab` zintegrowana z AD; zapytania o resztę internetu idą do forwardera `1.1.1.1` |
| DHCP (zakres `LAB` na `DC01`) | pula `10.10.10.100–10.10.10.200`; opcje: brama `10.10.10.1`, DNS `10.10.10.10`, domena `corp.lab` |
| Konwencja nazw | `DC01`, `DC02` (kontrolery), `FS01` (serwer plików, planowany), `SPR-PC01` (stacje robocze) |

<p align="center">
  <a href="../img/dhcp_dzierzawy.png"><img src="../img/dhcp_dzierzawy.png" width="760" alt="Konsola DHCP: dzierżawa dla SPR-PC01"></a><br>
  <sub><b>DHCP na DC01</b>: zakres <code>LAB</code>, dzierżawa <code>10.10.10.100</code> dla <code>SPR-PC01</code></sub>
</p>

### Struktura OU

```
corp.lab
└── CORP
    ├── Grupy
    ├── Nowe
    ├── Serwery
    ├── Stacje
    │   └── Sprzedaz          (SPR-PC01)
    └── Uzytkownicy
        ├── Administracja
        ├── IT
        ├── Ksiegowosc
        └── Sprzedaz
```

Użytkownicy i komputery są w OU według działów, a nie w domyślnych kontenerach `Users` i `Computers`, bo do kontenerów nie da się podpiąć GPO, a do OU tak. Konta testowe (np. `anna.nowak` w dziale Sprzedaż) nie mają uprawnień administratora na stacji.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="../img/ad_uzytkownicy.png"><img src="../img/ad_uzytkownicy.png" alt="Użytkownicy w OU działu Sprzedaż"></a><br>
      <sub><b>Użytkownicy</b> w OU <code>Uzytkownicy/Sprzedaz</code></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="../img/ad_komputer.png"><img src="../img/ad_komputer.png" alt="Komputer SPR-PC01 w OU Stacje/Sprzedaz"></a><br>
      <sub><b>Komputer</b> <code>SPR-PC01</code> w OU <code>Stacje/Sprzedaz</code></sub>
    </td>
  </tr>
</table>

## Weryfikacja

```bat
repadmin /replsummary                 :: podsumowanie replikacji między DC
repadmin /showrepl                    :: stan replikacji każdej partycji AD
dnscmd /info /forwarders              :: forwardery DNS
whoami & set logonserver              :: na stacji: kto jest zalogowany i który DC go uwierzytelnił
```

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="../img/repadmin.png"><img src="../img/repadmin.png" alt="Wynik repadmin /replsummary"></a><br>
      <sub><b>DC01</b>: <code>repadmin /replsummary</code>, replikacja między DC01 i DC02</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="../img/spr-pc01_domena.png"><img src="../img/spr-pc01_domena.png" alt="SPR-PC01: whoami i logonserver"></a><br>
      <sub><b>SPR-PC01</b>: użytkownik domenowy, uwierzytelniony przez <code>DC01</code></sub>
    </td>
  </tr>
</table>

## Snapshoty

Snapshoty robię ręcznie, na Helu (`qm snapshot`), przed każdym większym etapem, zawsze na **wyłączonej** VM.

```bash
qm shutdown 100
qm snapshot 100 <nazwa> --description "<co zawiera>"
qm start 100
qm listsnapshot 100            # lista; powrót: qm rollback 100 <nazwa> (na wyłączonej VM)
```
