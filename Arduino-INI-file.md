# Description

**Default**
```ini
[env:avnet_aesms_mt3620]
platform = azure
board = avnet_aesms_mt3620
framework = arduino
```

**Serial Monitor (PIO)**
```ini
monitor_port = COM6     ; select port
monitor_speed = 115200  ; select speed
```

**Delete Application**
```ini
board_build.delete = current ; empty key 'all' applications
```

**Copy Files**

copy list of files from project SRC folder to image-package, as certificates, settings, etc

path is /mnt/APP-GUID/filename or get path with **Storage_GetAbsolutePathInImagePackage()**
```ini
board_build.copy =  filename.1 filename.2 
```

**Use SDK**
```ini
board_build.sdk = C:/Program Files (x86)/Microsoft Azure Sphere SDK ; path to folder
; default is PIO folder
```

**Other**
```ini
build_unflags = -O0
build_flags = -Os -luser_so
```

# Experimental Mode

Enable unsupported API functions: libc, wolfssl

[headers and libraries](https://github.com/Wiz-IO/framework-azure/tree/master/Sysroots/2%2BBeta1905/ex)

```ini
board_build.ex_mode = enable ; empty key - disabled by default
```
