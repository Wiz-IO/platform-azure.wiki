At the beginning - Тhere is nowhere a license how to use the Azure Sphere, only recommendations.

and **This is not hack** ... ( maybe little )

[BaseAPI information](https://docs.microsoft.com/en-us/azure-sphere/app-development/baseapis)

_Significant portions of the following C standard library features are excluded:_
* file system paths (why not)
* terminal support (not need, for the most part FS is read only)
* ioctl and fcntl functions (need)
* authentication and authorization (!?)
* syscall functions
* System V 

So, what we know - Azure Sphere is built in large part by Open Source tools and libraries:
* GCC ( arm-poky-linux-musleabi )
* [Linux Kernel 4.x](https://3rdpartysource.microsoft.com/)
* [musl libc](https://www.musl-libc.org/)
* [libcurl](https://curl.haxx.se/libcurl/c/libcurl.html)
* [wolfSSL](https://www.wolfssl.com/)
* [Azure IoT C SDKs and Libraries](https://github.com/Azure/azure-iot-sdk-c)