# Serwer plików samba 🐧
---
### 1. Tworzenie systemu plików ZFS
Robimy to w zakładce **Disks > ZFS** Create: ZFS
Dodajemy nazwę i wybieramy dysk lub dyski. Wybieramy rozdzaj kompresji lub kompletnie ją wyłączamy ja wybrałem **lz4**. 
- Wybrałem lz4, ponieważ oferuje świetny kompromis między kompresją a zerowym obciążeniem procesora

### 2. Utworzenie kontenera LXC 📦
#### Moja konfiguracja
  - Debian 12
  - RAM 512 MB
  - CPU 1 rdzeń
  - statyczny adres IP
  - kontener **uprzywilejowany** (privileged): odznaczona opcja `Unprivileged container`
> ℹ️ Kontener jest uprzywilejowany świadomie. Użytkownik o UID 1000 w kontenerze to ten sam UID 1000 na hoście, więc pliki na dysku ZFS mają tego samego właściciela po obu stronach i nie trzeba mapować UID/GID. Root w takim kontenerze jest w praktyce rootem hosta, ale Samba nie jest wystawiona do internetu: działa w sieci lokalnej i przez Tailscale, bez przekierowanych portów na routerze, więc to akceptowalny kompromis w domowym labie.

### 3. Zamontowanie udziału ZFS w kontenerze LXC lub maszynie wirtualnej VM
Po utworzeniu kontenera LXC zanim jeszcze go uruchomimy w zakładce **Resources** klikamy **Add** > **Mount Point**. W **Storage** wybieramy pule ZFS, której chcemy użyć, a w **Path** wpisujemy pod jaką ścieżką ma się pojawić ten zasób w kontenerze np. **/data**.

---
### 4. Konfiguracja LXC
Pierwszym krokiem jest update
```bash
apt update -y && apt upgrade -y
```

Dodanie nowego użytkownika
```bash
adduser sebastian 
adduser sebastian sudo
```
---
> W przypadku systemu Debian wcześniej należy zainstalować pakiet `sudo`  apt install sudo

---
Zainstalowanie serwera plików Samba i funkcji sudo
```bash
apt install samba
```

Nadanie uprawnień nowemu użytkownikowi do zamontowanego systemu plików /data
```bash
sudo chown -R sebastian:sebastian /data
```
### 5. Konfiguracja Samba
Robimy kopie zapsaową pliku konfiguracji samba i dodajemy nowy plik smb.conf
```bash
cd /etc/samba
mv smb.conf smb.conf.old
```

Plik konfiguracyjny po edycji. Te parametry mówią o tym że każdą czynność wykonaną na plikach i folderach system będzie widział tak jakby zrobił to użytkownik **sebastian**. Pliki i foldery będą miały pełne uprawnienia dla właściciela i grupy.
```bash
[global]
   server string = SMBshare
   workgroup = WORKGROUP
   security = user
   map to guest = Bad User
   os level = 0
   preferred master = no
   local master = no
   #name resolve order = bcast host
   #hosts allow = 192.168.1.0/24
   #hosts deny = 0.0.0.0/0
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

Dodajemy nowego użytkownika do samba
```bash
smbpasswd -a sebastian
```
> Hasło do Samby powinno być inne niż hasło systemowe użytkownika dla zwiększenia bezpieczeństwa.

Ustawiamy usługę samba żeby sama się włączała po ponownym uruchomieniu kontenera i ją restartujemy
```bash
sudo systemctl enable smbd
sudo systemctl enable nmbd
sudo systemctl restart smbd
sudo systemctl restart nmbd
```
Po tej czynności powinniśmy mieć działający serwer plików. Możemy to sprawdzić przez wpisanie `smb://[IP_kontenera_LXC]` w np. Windows Explorer i zalogowaniu się wcześniej utworzonym użykownikiem samba.  

---
### ⚠️ Rozwiązywanie problemów
W przypadku systemu ubuntu trzeba dodatkowo dodać usługe do firewalla
```bash
sudo ufw allow Samba
sudo ufw status
```
