## Root Servers

- "crunchy"
  - 190G RAM
  - ~1T NVME storage
  - Runs MOTIS 2 instance
 
## Virtual Machines

- "vm-motis"
  - 70G RAM
  - 1T SATA storage
  - Runs MOTIS 1 instance, supposed to run a backup / staging MOTIS 2 instance in the future

- "vm-motis-import"
  - 50G RAM
  - 200G HDD storage
  - Runs https://routing-import.spline.de
  - Used to fetch and import GTFS files daily
  - Not enough resources to import OSM

## Shared Servers

- University Compute Servers
  - No root access
  - enough NFS storage
  - 400G RAM
  - can not be used constantly, depends on if it is needed by research groups and other students
  - can not be used in an automated way
  - Currently used only for OSM import
  