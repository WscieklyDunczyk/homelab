# Laboratorium Windows (Hel)

Izolowane środowisko do nauki administracji Windows Server i Active Directory. Działa na hoście **Hel** (Proxmox VE 9.2).

## Stan

| Element | Stan |
|---|---|
| Sieć labu `vmbr1` z NAT | ✅ gotowe |
| VM `DC01` (Windows Server 2022, z GUI) – instalacja, sterowniki VirtIO, statyczne IP, nazwa | ✅ gotowe |
| Domena `corp.lab`: `DC01` jako kontroler domeny (AD DS, DNS, DHCP) | ✅ gotowe |
| VM `DC02` (Windows Server Core, tylko konsola) jako drugi kontroler domeny, replikacja AD z `DC01` | ✅ gotowe |
| Stacja `SPR-PC01` (Windows 11) dołączona do domeny | ✅ gotowe |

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
| DNS na DC | wskazuje na siebie; forwardery: Pi-hole, `1.1.1.1` |
| Pula DHCP | `10.10.10.100–10.10.10.200` |
| Konwencja nazw | `DC01`, `DC02` (kontrolery), `FS01` (serwer plików), `SPR-PC01` (stacje robocze) |

## Snapshoty

Snapshoty robię ręcznie, na Helu (`qm snapshot`), przed każdym większym etapem, zawsze na **wyłączonej** VM. Snapshot włączonej VM bez RAM to stan jak po wyrwaniu wtyczki i grozi uszkodzeniem bazy AD (`NTDS.dit`).

```bash
qm shutdown 100
qm snapshot 100 <nazwa> --description "<co zawiera>"
qm start 100
qm listsnapshot 100            # lista; powrót: qm rollback 100 <nazwa> (na wyłączonej VM)
```
