# Kopie zapasowe

## Kontenery LXC na Mimirze (vzdump)

Proxmox VE ma wbudowane narzędzie `vzdump`, które robi pełną kopię kontenera lub maszyny wirtualnej. Ustawiam je jako zadanie w **Datacenter → Backup**.

| Ustawienie | Wartość |
|---|---|
| Co | kontenery LXC 100–102 |
| Kiedy | co niedzielę o 03:00 |
| Gdzie | osobny dysk SSD (nie ten sam, na którym działają kontenery) |
| Retencja | 5 ostatnich kopii (`keep-last=5`) |

<p align="center">
  <a href="../img/backup_job.png"><img src="../img/backup_job.png" alt="Zadanie backupu w Proxmoxie"></a><br>
  <sub><b>Datacenter → Backup</b> na Mimirze: niedziela 03:00, dysk <code>backup-ssd</code>, kontenery 100–102</sub>
</p>

Dlaczego tak:

- **Osobny dysk:** awaria dysku systemowego nie zabiera ze sobą kopii.
- **Niedziela 03:00:** usługi są wtedy najmniej używane.
- **5 kopii:** wystarcza, żeby cofnąć się o ponad miesiąc, a nie zapycha dysku.

Odtworzenie kontenera z kopii robię w GUI: wybór storage z kopiami → **Backups** → kopia → **Restore**. Z konsoli hosta:

```bash
pct restore <VMID> <ścieżka_do_pliku_kopii> --storage <storage_docelowy>
```

## Do zrobienia

- [ ] Kopie zapasowe na Helu, w tym maszyn wirtualnych labu Windows
