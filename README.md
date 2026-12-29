# DBA Automation – DBAD26

En simulerad databasdriftmiljö för kursen Automation och skripting.
Alla data, loggar och konfigurationsvärden är fiktiva.
Ingen databashanterare behövs.

## Startfiler

- `logs/demo.log` – Demonstrationslogg för lärarens exempel.
- `logs/database.log` – Loggfil för studentens praktiska arbete.
- `config/database.conf` – Simulerad konfigurationsfil.
- `data/` – Fiktiva CSV-filer för backupövningar.

## Logganalys

### Analys av demonstrationslogg

Kör följande kommando från projektets rotkatalog:

```bash
bash scripts/analyze-demo.sh
```

Skriptet identifierar samtliga rader som innehåller ERROR i
`logs/demo.log` och sparar resultatet i `reports/demo-errors.txt`.

### Analys av databaslogg

Kör följande kommando från projektets rotkatalog:

```bash
bash scripts/analyze-log.sh
```

Skriptet identifierar samtliga rader som innehåller ERROR i
`logs/database.log` och sparar resultatet i `reports/errors.txt`.

## Säkerhetskopiering

### Säkerhetskopiering av data och konfigurationsfiler

Kör följande kommando från projektets rotkatalog:

```bash
bash scripts/backup-demo.sh
```

Skriptet skapar en komprimerad säkerhetskopia av katalogerna
`data/` och `config/`.

Säkerhetskopian sparas som `files.tar.gz` i en tidsstämplad
katalog under `backups/`.

## Konfigurationshantering med Bash

### Uppdatering av loggnivå

Kör följande kommando från projektets rotkatalog:

```bash
bash scripts/configure-demo.sh
```

Skriptet ändrar `log_level` till `WARNING` i `config/database.conf`.

En säkerhetskopia av den tidigare konfigurationen sparas i
`backups/database-before.conf`.

Den uppdaterade loggnivån visas i terminalen.

### Aktivering av säkerhetskopiering

Kör följande kommando från projektets rotkatalog:

```bash
bash scripts/configure.sh
```

Skriptet ändrar `backup_enabled` från `false` till `true` i
`config/database.conf`. Övriga inställningar lämnas oförändrade.

En säkerhetskopia av den tidigare konfigurationen sparas i
`backups/database-before-configure.conf`.

Det uppdaterade värdet visas i terminalen.

## Konfigurationshantering med Ansible

Ansible används för att automatisera konfigurationen av den
simulerade databasdriftmiljön.

### Filer

- `ansible/inventory.yml` – Anger localhost som mål för körningen.
- `ansible/demo.yml` – Demonstrerar skapande av en katalog och ändring av loggnivå.
- `ansible/playbook.yml` – Automatiserar konfigurationen av databasdriftmiljön.

### Demonstration – demo.yml

Playbooken utför följande åtgärder:

- Skapar katalogen `backups/demo-managed` om den saknas.
- Sätter katalogens rättigheter till `0750`.
- Ändrar `log_level` till `ERROR` i `config/database.conf`.
- Sätter konfigurationsfilens rättigheter till `0640`.

Kör följande kommando från projektets rotkatalog:

```bash
ansible-playbook -i ansible/inventory.yml ansible/demo.yml
```

### Egen playbook – playbook.yml

Playbooken utför följande åtgärder:

- Skapar katalogen `backups/managed` om den saknas.
- Sätter katalogens rättigheter till `0750`.
- Ändrar `max_connections` till `150` i `config/database.conf`.
- Sätter konfigurationsfilens rättigheter till `0640`.
- Lämnar övriga konfigurationsvärden oförändrade.

### Körning

Kör följande kommandon från projektets rotkatalog.

Kontrollera syntaxen:

```bash
ansible-playbook -i ansible/inventory.yml ansible/playbook.yml --syntax-check
```

Förhandsgranska ändringarna:

```bash
ansible-playbook -i ansible/inventory.yml ansible/playbook.yml --check --diff
```

Kör playbooken:

```bash
ansible-playbook -i ansible/inventory.yml ansible/playbook.yml
```

### Verifiering

Kontrollera att katalogen har skapats, att rättigheterna är
korrekta och att konfigurationsvärdet har uppdaterats:

```bash
ls -ld backups/managed
ls -l config/database.conf
grep '^max_connections=' config/database.conf
```

Förväntat resultat:

- Katalogens rättigheter är `0750` (drwxr-x---).
- Konfigurationsfilens rättigheter är `0640` (-rw-r-----).
- Konfigurationsvärdet är `max_connections=150`.

### Idempotens

Playbooken är idempotent, vilket innebär att upprepade körningar
inte genomför några ytterligare ändringar när det önskade
tillståndet redan har uppnåtts.

Detta kan verifieras genom att köra playbooken ytterligare en gång.

Förväntat resultat i PLAY RECAP:

```text
ok=2    changed=0    unreachable=0    failed=0
```
