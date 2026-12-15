# Kopie zapasowe

## Kontenery LXC na Mimirze (vzdump)

Proxmox VE ma wbudowane narzędzie `vzdump`, które robi pełną kopię kontenera lub maszyny wirtualnej. Ustawiam je jako zadanie w **Datacenter → Backup**.

| Ustawienie | Wartość |
|---|---|
| Co | kontenery LXC 100–102: system i konfiguracja, bez danych z punktu montowania |
| Kiedy | co niedzielę o 03:00 |
| Tryb / kompresja | `snapshot` (kontenery działają w trakcie kopii) / `zstd` |
| Gdzie | storage `backup-ssd`: osobny dysk SSD, więc awaria dysku systemowego nie zabiera kopii |
| Retencja | 5 ostatnich kopii (`keep-last=5`, ustawione w storage `backup-ssd`) |

<p align="center">
  <a href="../img/backup_job.png"><img src="../img/backup_job.png" alt="Zadanie backupu w Proxmoxie"></a><br>
  <sub><b>Datacenter → Backup</b> na Mimirze: niedziela 03:00, dysk <code>backup-ssd</code>, kontenery 100–102</sub>
</p>

Odtworzenie kontenera z kopii robię w GUI: wybór storage z kopiami → **Backups** → kopia → **Restore**. Z konsoli hosta:

```bash
pct restore <VMID> <ścieżka_do_pliku_kopii> --storage <storage_docelowy>
```
