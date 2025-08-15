Our dataset can be synced using HTTP:

**HTTP:**
```bash
wget --mirror -l 1 --no-parent --no-directories --accept gtfs.zip -e robots=off https://api.transitous.org/gtfs/
```