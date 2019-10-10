## Accaunt - Azure Active Directory ( AAD )

You need email at hotmail.com or ... or account at Microsoft

Example: **wizio(@)hotmail.com**

goto **Azure Portal** -> Azure Active Directory -> Users -> **New user**

Enter:

* Name: Your Name ( does not matter )
* User name: azure(@)**wiziohotmail**.onMicrosoft.com 

( azure@ as your preferences, **wiziohotmail** as your email )

Create User

Select this user -> Directory role -> ADD -> **Global administrator**


## Azure Sphere Device Communication Service (manually)
**( _If you have installed SDK skip this_ )**

**TAP-Windows Adapter V9**
* [OpenVPN](https://openvpn.net/community-downloads/) Windows 8/10
* [Windows 8 / 10](https://)
* [Windows 7](https://github.com/OpenVPN/tap-windows6/files/2037295/Tap-Driver.9.00.00.21.zip)

Open [Windows - Control Panel\Network and Internet\Network Connections](https://docs.microsoft.com/en-us/azure-sphere/media/change-adapter-options.png) Change Adapter settings

* Select TAP-Windows Adapter V9 and rename to: **Asure Sphere**
* Adapter Properties - Configure - set **Media always on**
* Adapter Properties - uncheck all without TCP/IPv4
* TCP/IPv4 Properties - use static IP: **192.168.35.1** Mask: 255.255.255.0
* Test: ping 192.168.35.1

[Download](https://github.com/Wiz-IO/LIB/raw/master/azure/AzureSphereDeviceCommunicationService.zip) 
* **Azure Sphere Device Communication Service** ( it is folder from SDK ) 
* And unpack anywhere
* Open folder, INSTALL.BAT **Run as Administrator**
* Go to Windows Services and run this service (mode auto)

**Sometime Windows Defender(?) remove Service !?!**

[How is is work](https://image.slidesharecdn.com/iotsaturdaypn2019azuresphere-190619081121/95/azure-sphere-23-638.jpg?cb=1560931975)

Test: **azsphere dev show-attached**
