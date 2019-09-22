# Linux
* [Linux version 4.9.182-mt3620-azure-sphere](https://3rdpartysource.microsoft.com/)
* gcc version 8.2.0
* 1 Mon Jul 15 09:36:54 UTC 2019
* "sudo" - [Hardware Pluton Subsytem](https://github.com/Wiz-IO/platform-azure/wiki/Pluton)
* libc - [musl](https://www.musl-libc.org/)
* ssl - [wolf](https://www.wolfssl.com/)

```
/proc/cpuinfo
processor: 0
model name: ARMv7 Processor rev 3 (v7l)
BogoMIPS: 52.00
Features: half thumb fastmult vfp edsp thumbee neon vfpv3 
          tls vfpv4 idiva idivt vfpd32 lpae evtstrm 
CPU implementer: 0x41
CPU architecture: 7
CPU variant: 0x0
CPU part: 0xc07
...
```

```
/proc/meminfo
MemTotal:           3532 kB
MemFree:             692 kB
MemAvailable:       1092 kB
Buffers:               0 kB
Cached:              116 kB
SwapCached:            0 kB
Active:              656 kB
Inactive:             68 kB
Active(anon):        608 kB
...
```

# File System
* rootfs
* ramfs
* tmpfs
* devtmpfs
* sockfs
* pipefs
* asxipfs
* littlefs
* ...

# User FS

APPLICATION FOLDER: /mnt/apps/GUID/ ( read only )
* /mnt/apps/GUID/app_manifest.json
* /mnt/apps/GUID/packed_files
* /mnt/apps/GUID/bin
* * /mnt/apps/GUID/bin/application-name

STORADE FOLDER: /mnt/config/GUID/ ( read-write, size = "MutableStorage": { "SizeKB": N } )
* /mnt/config/GUID/default ( MutableStorage filename )

_GUID = ComponentId from app_manifest.json_

# Certificates
* BaltimoreCyberTrustRoot.pem
* GeoTrust_Global_CA.pem
* GeoTrust_Primary_CA.pem
* GlobalSign_Root_CA.pem
* GoDaddy_Class2_Certification_Authority.pem
* Thawte_Primary_Root_CA.pem
* VeriSign_Class3_Public_Primary_Certification_Authority_G5.

