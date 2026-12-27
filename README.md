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
        
        `bash scripts/analyze-demo.sh`

The report is saved in `reports/demo-errors.txt`. The script automatically identifies all ERROR lines in the `logs/demo.log` file and saves it
as a text file in  `reports/demo-errors.txt`.

### Script that targets the `logs/database.log` file.

Run from the project root:

        `bash scripts/analyze-log.sh`

The report is saved in `reports/errors.txt`. The script automatically identifies all ERROR lines in the `logs/database.log` file and saves it 
as a text file in `reports/errors.txt`. 



