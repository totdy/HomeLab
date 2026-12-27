# Source code
https://github.com/totdy/HomeLab
# References
![20261204_104925.jpg|300](screens/20261204_104925.jpg) ![20261204_104947.jpg|300](screens/20261204_104947.jpg)
# Description 
## Hardware
- Zima Board 2 16GB RAM 64GB eMMC (58.3GB usable), used 320€
	- ![zimaboard-2.png|300](references/zimaboard-2.png)
	- Intel N150, 2× onboard SATA 3.0 + SATA power (Y-cable), 2× 2.5GbE, Mini DisplayPort only for video
	- PCIe slot is x4 physical but **PCIe 3.0 x2** electrical (~2GB/s), **no bifurcation**
	- 12V/5A 60W adapter, enough for 2× 3.5" HDDs on the Y-cable
- Zima NAS Cage, used 30€
	- ![2-bay-hdd-rack-tray-for-zimaboard-2.png|300](references/2-bay-hdd-rack-tray-for-zimaboard-2.png)
- Seagate 1TB 3.5 HDD ST1000DM010, owned
	- ![Seagate-ST1000DM010.jpeg|300](references/Seagate-ST1000DM010.jpeg)
- WD Black 1TB 3.5 HDD WD1001FAES-75W7A0, used 25€
	- Old desktop drive, watch SMART (Reallocated / Pending sectors RAW = 0)
	- ![wd-black.png|300](references/wd-black.png)
- Micron 512GB NVMe SSD (MTFDKCD512QFM), owned
	- ![Micron-nvme-512gb.jpg|300](references/Micron-nvme-512gb.jpg)
- Solidigm 512GB NVMe SSD (SSDPFPNU512GZ), used 34€
	- ![Solidigm-nvme-512gb.jpg|300](references/Solidigm-nvme-512gb.jpg)
- JEYI M.2 NVME SSD to PCIe 4.0 x4 adapter (passive), 7.74€
	- ![Jeyi-nvme-to-pcie-4x4.jpg|300](references/Jeyi-nvme-to-pcie-4x4.jpg)
- WD 1TB 2.5 HDD Elements usb drive, owned
	- ![wd-elements.jpeg|300](references/wd-elements.jpeg)
- LMP Mini DisplayPort to HDMI adapter, used 5€
	- ![mini-dp-to-hdmi.jpeg|300](references/mini-dp-to-hdmi.jpeg)
 
## Storage layout 
 
| Device                               | Role                                                               |
| ------------------------------------ | ------------------------------------------------------------------ |
| eMMC 58GB                            | TrueNAS OS (boot)                                                  |
| NVMe 512GB (PCIe adapter)            | `apps` pool: Docker apps, GreenhouseCMS DB, TrueNAS system dataset |
| 2 x 1TB HDD (onboard SATA + Y-cable) | `hdds` pool: ZFS mirror for files and backups, spin down at night  |
| 1TB WD Elements USB                  | Offline backup copy                                                |
 
## Software
- TrueNAS Community Edition https://www.youtube.com/watch?v=67KtKoW4IM0
	- Installed on eMMC
	- ZFS: NVMe `apps` pool + HDD mirror pool (RAID 1)
	- System dataset on `apps` pool (keeps logs off eMMC and HDDs)
	- HDD standby enabled so the drives can sleep
- Immich https://www.youtube.com/watch?v=1zTgrPP4CoU
- SyncThing
	- Obsidian vault sync only, music is copied manually over SMB
	- Config in `apps/syncthing/config`, vault in `apps/syncthing/obsidian` (mounted as additional storage at `/obsidian`)
- Docker
	- Local GreenhouseCMS host (Vue + FastAPI + SQLite + nginx)
	- Expose nginx on port **30080** (80 is taken by the NAS UI), add `restart: unless-stopped`
	- Daily ZFS snapshot of `apps/greenhousecms`, replicated to `hdds/backups/greenhousecms` (see Schedules)
 
### OS decisions
- **ZimaOS Plus** (shipped on eMMC): it's Chinese and mostly closed source, no ZFS. 
	- Note the device ID before wiping.
- **Umbrel**: tested from NVMe, works, but its FailSafe ZFS mirror moves all of `/home` and apps onto the HDDs, so they never sleep.
- **FygoOS**: it's Chinese and mostly closed source
- **OpenMediaVault**: not liked. 
- **Proxmox**: too much.
- **TrueNAS**: chosen. Open source, ZFS, apps on NVMe, HDDs can sleep.
 
## Schedules
Everything runs in the daytime so the HDDs can sleep at night.
 
### Disks
- `sda`, `sdb`: standby after 10 min, power level 127, SMART checks on
 
### TrueNAS
 
| Task                                                   | Schedule                          | Keep    | Notes                                    |
| ------------------------------------------------------ | --------------------------------- | ------- | ---------------------------------------- |
| Scrub `hdds` and `apps`                                | Sunday 13:00                      |         |                                          |
| Snapshot `hdds`                                        | Daily 18:00                       | 1 month | Excludes `hdds/backups/greenhousecms` and `hdds/backups/obsidian` |
| Snapshot `apps/greenhousecms`                          | Daily 18:00                       | 1 week  |                                          |
| Replication `apps/greenhousecms` → `hdds/backups/greenhousecms` | Automatic after the `apps` snapshot | 1 month |                                    |
| Snapshot `apps/syncthing/obsidian`                     | Daily 18:00                       | 1 week  |                                          |
| Replication `apps/syncthing/obsidian` → `hdds/backups/obsidian` | Automatic after the `apps` snapshot | 1 month |                                    |
| SMART short test, all disks                            | Daily 10:00                       |         |                                          |
| SMART long test, `sda` and `sdb`                       | 1st of the month 11:00            |         |                                          |
 
### Immich
 
| Job                  | Schedule     |
| -------------------- | ------------ |
| External libs check  | Daily 12:00  |
| DB dump              | Daily 13:00  |
| Missing files        | Daily 14:00  |
| Unmonitored files    | Daily 14:00  |
| Files checksum       | Daily 14:00  |
| Daily jobs           | Daily 16:00  |
 
## Notes
- Do **not** put a GPU (1050 Ti) straight in the PCIe slot: up to 75W from the slot, board is 60W total. Only with an externally powered riser/dock. Video on GPU won't show BIOS anyway.
- Expansion options for later (slot is shared, needs a switch chip, not bifurcation):
	- SU-EM5204 **A3 (F50903)**: PCIe 3.0 x2 switch, 4× M.2 at x1 (~830MB/s each). Avoid A2 (PCIe 2.0, ~400MB/s)[ Aliexpress ](https://www.aliexpress.com/item/1005006076170612.html?spm=a2g0o.cart.0.0.202b7f06VAhR3u&mp=1&pdp_npi=6%40dis%21EUR%21EUR%2055.82%21EUR%2055.82%21%21EUR%2055.82%21%21%21%4021613b2717963824703955164e102a%2112000035617562153%21ct%21PT%212776839403%21%211%210%21)
	- 10Gtek ASM1166 M.2 to 6× SATA in one A3 slot, for an eSATA 2-bay enclosure (own power) via SATA to eSATA cables[ Aliexpress ](https://www.aliexpress.com/item/1005006896001364.html?spm=a2g0o.cart.0.0.202b7f06VAhR3u&mp=1&pdp_npi=6%40dis%21EUR%21EUR%2055.55%21EUR%2025.49%21%21EUR%2025.49%21%21%21%4021613b2717963824703955164e102a%2112000038646089373%21ct%21PT%212776839403%21%211%210%21)
	- Passive multi-NVMe / M.2 Key-E splitter cards will **not** work (no bifurcation)[ Aliexpress ](https://www.aliexpress.com/item/1005012950783537.html?spm=a2g0o.cart.0.0.18597f06rmw3KB&mp=1&pdp_npi=6%40dis%21EUR%21EUR%2031.60%21EUR%2031.60%21%21EUR%2031.60%21%21%21%400b1585c117963826513253546e0f65%2112000059865046983%21ct%21PT%212776839403%21%211%210%21)
 
## Total cost 
421.74€ (320 + 30 + 25 + 34 + 7.74 + 5)
# Tasks 
To buy
- [x] 1TB 3.5 HDD (WD Black WD1001FAES)
- [x] 500GB SSD (Solidigm 512GB NVMe)
- [x] PCIE to NVME card
- [x] Mini DisplayPort to HDMI adapter
 
To do
- [x] Note ZimaOS device ID / Plus status
- [x] Download TrueNAS CE ISO (current stable, not RC/BETA), check SHA256
- [x] Install TrueNAS on eMMC, set it as first boot entry
- [x] Create `apps` pool on NVMe and mirror pool on HDDs, move system dataset to `apps`
- [x] Enable HDD standby, monthly scrub, SMART tests
- [x] Deploy 
	- [x] GreenhouseCMS
	- [x] Immich
	- [x] SyncThing
- [ ] Set DHCP reservation for the ZimaBoard on the router