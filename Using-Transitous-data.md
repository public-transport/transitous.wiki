Our dataset can be synced using HTTP:

**HTTP:**
```bash
wget --limit-rate=30m --mirror -l 2 --no-parent --cut-dirs=2 --no-host-directories --include-directories=source-data/processed,source-data/processed/scripts --accept .zip --accept .lua --accept config.yml --accept license.json -e robots=off https://api.transitous.org/source-data/processed/
```