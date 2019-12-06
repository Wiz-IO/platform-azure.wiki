
* [SDK on GitHub](https://github.com/MediaTek-Labs/mt3620_m4_software)
* [Documentation](https://support.mediatek.com/AzureSphere/mt3620/M4_API_Reference_Manual/)
* Example [Hello World](https://github.com/Wiz-IO/platform-azure/tree/master/Examples/MTK_HelloWorld)


## INI
```ini
[env:avnet_aesms_mt3620]
platform = azure
board = avnet_aesms_mt3620
framework = mediatek

;;; default config
build_flags = -DOSAI_BARE_METAL

;;; FreeRTOS enable and config
;board_build.freertos = enable
;board_build.float = hard
;build_flags = -DRETARGET

monitor_port = COM10
monitor_speed = 115200
```

