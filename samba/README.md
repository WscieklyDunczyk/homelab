# Serwer plików Samba 🐧

### 1. Pula ZFS

W Proxmoxie: **Disks → ZFS → Create: ZFS**. Podaję nazwę, wybieram dysk lub dyski i rodzaj kompresji: **lz4**, bo daje dobry kompromis między stopniem kompresji a obciążeniem procesora, które jest przy niej praktycznie zerowe.

### 2. Kontener LXC 📦

#### Moja konfiguracja

- Debian 12
- RAM 512 MB
- CPU 1 rdzeń
- statyczny adres IP
- kontener **uprzywilejowany** (privileged): odznaczona opcja `Unprivileged container`

> ℹ️ Kontener jest uprzywilejowany świadomie. Użytkownik o UID 1000 w kontenerze to ten sam UID 1000 na hoście, więc pliki na dysku ZFS mają tego samego właściciela po obu stronach i nie trzeba mapować UID/GID. Root w takim kontenerze jest w praktyce rootem hosta, ale Samba nie jest wystawiona do internetu: działa w sieci lokalnej i przez Tailscale, bez przekierowanych portów na routerze, więc to akceptowalny kompromis w domowym labie.

### 3. Zamontowanie puli ZFS w kontenerze

Po utworzeniu kontenera, jeszcze przed jego uruchomieniem, w zakładce **Resources** klikam **Add → Mount Point**. W **Storage** wybieram pulę ZFS, a w **Path** ścieżkę, pod którą zasób ma się pojawić w kontenerze, np. `/data`.

### 4. Konfiguracja kontenera

Aktualizacja systemu i instalacja `sudo` (w szablonie Debiana go nie ma):

```bash
apt update && apt upgrade -y
apt install sudo
```

Nowy użytkownik z uprawnieniami `sudo`:

```bash
adduser sebastian
adduser sebastian sudo
```

Instalacja Samby i nadanie użytkownikowi praw do zamontowanego katalogu `/data`:

```bash
apt install samba
chown -R sebastian:sebastian /data
```

### 5. Konfiguracja Samby

Odkładam domyślny plik konfiguracyjny jako kopię zapasową i tworzę nowy `smb.conf`:

```bash
cd /etc/samba
mv smb.conf smb.conf.old
nano smb.conf
```

Każdą operację na plikach w udziale system widzi tak, jakby wykonał ją użytkownik **sebastian** (`force user`, `force group`). Pliki i katalogi dostają pełne uprawnienia dla właściciela i grupy.

```ini
[global]
   server string = SMBshare
   workgroup = WORKGROUP
   security = user
   map to guest = Bad User
   os level = 0
   preferred master = no
   local master = no
[data]
   path = /data
   force user = sebastian
   force group = sebastian
   create mask = 0774
   force create mode = 0774
   directory mask = 0775
   force directory mode = 0775
   browseable = yes
   writable = yes
   read only = no
   guest ok = no
```

Dodaję użytkownika do Samby:

```bash
smbpasswd -a sebastian
```

> Hasło do Samby jest inne niż hasło systemowe użytkownika.

Włączam usługi przy starcie kontenera i restartuję je:

```bash
systemctl enable smbd nmbd
systemctl restart smbd nmbd
```

### 6. Sprawdzenie

W Eksploratorze Windows wpisuję `\\[IP_kontenera]\data` (na Linuksie i macOS: `smb://[IP_kontenera]/data`) i loguję się użytkownikiem Samby.
