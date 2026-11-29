# HABIT_GRID Encrypted Backup

Snapshot cifrati AES-256-CBC (`PBKDF2`, 200k iterazioni) di `HABIT_GRID`.
La chiave risiede esclusivamente nel macOS Keychain (`service=habit-grid-backup-key`).

## Ripristino rapido
```bash
python3 /Users/michelepozzani/Developer/Active/habit-blog-tracker/backup_cloud.py restore ~/.habit-grid-backup/data.json.enc ~/Desktop/data_restored.json
```
