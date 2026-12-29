# DBA Automation – DBAD26

En simulerad databasdriftmiljö för kursen Automation och skripting.
Alla data, loggar och konfigurationsvärden är fiktiva. Ingen databashanterare behövs.

## Startfiler
- `logs/demo.log`: demonstrationslogg för lärarens exempel.
- `logs/database.log`: loggfil för studentens praktiska arbete.
- `config/database.conf`: simulerad konfiguration.
- `data/`: fiktiva CSV-filer för backupövningar.

## Log analysis

### Script that targets the `logs/demo.log` file.

Run from the project root:
        
        bash scripts/analyze-demo.sh

The report is saved in `reports/demo-errors.txt`. The script automatically identifies all ERROR lines in the `logs/demo.log` file and saves it
as a text file in  `reports/demo-errors.txt`.

### Script that targets the `logs/database.log` file.

Run from the project root:

        bash scripts/analyze-log.sh

The report is saved in `reports/errors.txt`. The script automatically identifies all ERROR lines in the `logs/database.log` file and saves it 
as a text file in `reports/errors.txt`. 

## Backup

### Backup script for data and configuration files

Run from the project root:

    bash scripts/backup-demo.sh

The script creates a compressed backup of the `data/` and `config/`
directories. The backup is saved as `files.tar.gz` in a timestamped
directory under `backups/`.

## Configuration

### Script that updates the log level

Run from the project root:

    bash scripts/configure-demo.sh

The script updates `log_level` to `WARNING` in `config/database.conf`.
A backup of the previous configuration is saved in
`backups/database-before.conf`.

The updated log level will be  displayed in the terminal.

### Script that enables backups

Run from the project root:

    bash scripts/configure.sh

The script changes `backup_enabled` from `false` to `true`
in `config/database.conf`. All other settings remain unchanged.

A backup of the previous configuration is saved in
`backups/database-before-configure.conf`.

The updated value is displayed in the terminal.
