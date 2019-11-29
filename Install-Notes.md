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

**If you install SDK 19.10 the uploader will stop work (manualy - work)**

**TAP-Windows Adapter V9**
* [Windows 8 / 10 from OpenVPN](https://openvpn.net/community-downloads/) 
* [Windows 7](https://github.com/OpenVPN/tap-windows6/files/2037295/Tap-Driver.9.00.00.21.zip)
* [GitHub](https://github.com/OpenVPN/tap-windows6)
*
* Install TAP driver **Run as Administrator**
* Go to installed folder and **Run as Administrator** file **addtap.bat** ( edit paths if need )
* Open [Control Panel\Network and Internet\Network Connections](https://docs.microsoft.com/en-us/azure-sphere/media/change-adapter-options.png) Change Adapter settings
*
* Select TAP-Windows Adapter V9 and rename to **Asure Sphere**
* TCP/IPv4 Properties - use static IP: **192.168.35.1** Mask: 255.255.255.0
* Test: ping 192.168.35.1

[Download AzureSphereDeviceCommunicationService](https://github.com/Wiz-IO/LIB/raw/master/azure/AzureSphereDeviceCommunicationService.zip) 
* **Azure Sphere Device Communication Service** ( is folder from Microsoft SDK ) 
* And unpack anywhere ( C:\Program Files (x86)\Microsoft Azure Sphere SDK )
* Open folder and **Run as Administrator** **INSTALL.BAT**  ( edit paths if need )

**Sometime Windows Defender(?) remove Service !?!**

[How is is work](https://image.slidesharecdn.com/iotsaturdaypn2019azuresphere-190619081121/95/azure-sphere-23-638.jpg?cb=1560931975)

Test: **azsphere dev show-attached**

## SDK 19.10 workaroud

1. Copy contents of 19.10 SDK folder:     C:\Program Files (x86)\Microsoft Azure Sphere SDK\Tools

   to platformio folder that has azsphere:  C:\Users\XXXXX\.platformio\packages\tool-azure\azsphere

2. Change common.py in .platformio folder: C:\Users\XXXXX\.platformio\platforms\azure\builder\frameworks

   Look for def dev_image_pack(target, source, env):  then modify two lines as follows:

   cmd.append("image")

   Change this to:

   cmd.append("image-package")

   cmd.append("package-application")

   Change this to: 

   cmd.append("pack-application")
