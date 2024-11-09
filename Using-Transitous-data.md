Our dataset can be synced using rsync or HTTP:

**rsync:**
```bash
rsync -ravz --progress routing.spline.de::transitous/*.zip /path/to/dest
```

**HTTP:**
```bash
wget --mirror -l 1 --no-parent https://routing.spline.de/gtfs/
```