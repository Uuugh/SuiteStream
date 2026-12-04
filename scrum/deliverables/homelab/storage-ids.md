# Taichi storage: devices, serials, UUIDs

Part of `README.md`. Source: the block-device listing you pasted (it began at sdm; sda to sdl were not included; serials are cut in the listing, full serials from the runbook in brackets) and the Taichi runbook.

| Device | Model, serial | Contents, UUID, free | Mount / use |
|---|---|---|---|
| nvme1n1 953.9G | KIOXIA KXG60ZNV1T02, 40SA80 | p1 1007K; p2 vfat 1G UUID D0C4-F0CE; p3 LVM2 952.9G (PV M3lqm8-2PRL-fVyz-Bddo-BD5c-GLdI-Cgm7L7): pve-swap 96G, pve-root 96G ext4, thin pool pve-data (tmeta, tdata, tpool) 730G | / ; pve-vm--109--disk--0, pve-vm--110--disk--0 (32G each) |
| nvme0n1 1.9T | SOLIDIGM P44 Pro SSDPFKKW020X7, SDC7N4 | LVM2 (PV g2LrXx-qNCF-RmBR-6C7K-Uffd-ZZRA-giHIeG), thin pool solidigm 1.8T (tmeta 15.9G) | solidigm-vm--101--disk--1, 102--0, 103--2, 105--0, 106--0, 107--0, 108--0, 120--0/1/2, 130--0/1, 140--0, 150--0 (101 19G, 102/103/105/106/107/108 32G, 120 65G, 130 100G, 140 20G, 150 32G) |
| sdm 1T | WDC WD100..., WD-WX2 | sdm1 label Games, ntfs, UUID 46812AEF71C0B956 | |
| sdn 238.5G | KINGSTON SVP100S2256G, Y1BS10 (Y1BS106WTEUZ) | sdn1 label Win, ntfs, UUID 0BCE9E451EF3E43A | |
| sdo, sdp 238.5G | KINGSTON SVP100S2256G x2: 90TY10 (90TY1028Y1DK), Y1BS10 (Y1BS107BTEUZ) | sdo1/sdp1 zfs_member SSD_POOL (pool id 11449331340516324847), sdo9/sdp9 8M. One mirror | /mnt/SSD |
| sdq 465.8G | SAMSUNG HN-M500MBB, S2R7J9 | sdq1 label backups, ext4 (runbook says exFAT), UUID c938f729-31ac-4691-9bce-e7ac330d4afb, 92.3G free | /mnt/backu... (cut); PBS datastore /mnt/backups/pbs |
| sdr 465.8G | TOSHIBA MK5055GSX, 79MLS5 (79MLS54ZS) | sdr1 label store, ext4, UUID 6746368c-5b13-4c26-90e4-62153f9e32fc, 154.3G free | /mnt/store |
| sds 2.7T | ST3000DM001 in ASMedia 6618SUS3 USB dock (174c:55aa), Z1F0GB | sds1 label asmedia, ext4, UUID acd3bd2c-5bf3-4c01-9ea4-21d3272f9f6c, 778.2G free | /mnt/asmed... (cut); /mnt/asmedia is the Kopia target |
| sr0 1024M | Optiarc | optical | |

Filesystem UUIDs:
- pve-swap 2883f765-0695-413a-8581-eb710c3e34d3
- pve-root 0871c452-c4d8-4f75-ace4-d90f78800ccb (79.3G free)
- vm-109 45bff4d2-f783-4796-893a-8f066bb66a39
- vm-110 db771b3b-e16e-40f8-97ee-9642507c59d1
- CT101 38ba137d-6142-4d4b-9c87-e7bdb96a2209
- CT102 7770f84b-ded2-4113-bfd2-053731f0a692
- CT103 7727f795-5f97-4968-b39b-bd9eab3f8122
- CT105 3976547c-1aa6-4d33-b38b-0c9cee93cfe6
- CT106 06bea0a4-4289-42c0-a748-06e27cbe3216
- CT108 6180f48b-d901-4810-b1e1-662cc1932f86
- CT107 ec211fb0-35c8-480e-859b-218abdb95316

## NAS_POOL (4 x raidz1 of 3 disks, /mnt/NAS, on the EMC KTN-STL3)
| vdev | Disk 1 | Disk 2 | Disk 3 |
|---|---|---|---|
| raidz1-0 | ST6000VN001-2BB186 ZR140T3Q | ST6000NE0021-2EN11C ZA1FHYK3 | ST6000NE0021-2EN11C ZA1FJEMJ |
| raidz1-1 | ST6000VN001-2BB186 ZR11CPAZ | ST6000VN001-2BB186 ZCT2AMQ4 | ST6000DM001-1XY17Z Z4D2A74P |
| raidz1-2 | ST12000NT001-3LX101 ZRT016Q4 | ST12000NT001-3LX101 ZRT11NH2 | ST12000VN0008-2YS101 ZRT1FX9V |
| raidz1-3 | ST4000DM000-1F2168 W3009EZR | ST4000DM000-1F2168 W300SM0F | ST4000DM000-1F2168 Z301PJJ6 |
