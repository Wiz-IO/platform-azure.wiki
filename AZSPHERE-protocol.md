[**Research Source Codes Folder**](https://github.com/Wiz-IO/azure-sphere-reverse-engineering)

The **azsphere.exe** is a simple [REST-API](https://github.com/Wiz-IO/LIB/blob/master/TAP_TUN_SLIP/rest_api.py) client over HTTPS ... https://192.168.35.1/2
* Client/Server certificate
* [Elliptic Curve Private Key](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography)

The module/server listen:
* **UART** [Slip](https://en.wikipedia.org/wiki/Serial_Line_Internet_Protocol) to [Tun/Tap](https://en.wikipedia.org/wiki/TUN/TAP) interface ( SerialSlipToTunService.exe )
* * BaudRate = 921600
* * Parity = None
* * DataBits = 8
* * StopBits = One
* * Handshake = RequestToSend

* **WiFi**
* * prod.deviceauth.sphere.azure.net
* * preprod.deviceauth.sphere.azure.net
* * staging.deviceauth.sphere.azure.net
* * int.deviceauth.sphere.azure.net

# Commands

**azsphere device show-attached**
* GET http://192.168.35.2/device/security_state
* {"securityState":"SECURE","generalPublicKey":"22...67","deviceIdentityPublicKey":"E1...3E"}

**Get Status**
* GET https://192.168.35.2/status
* {"uptime":288} 

**azsphere device sideload delete**
* DELETE https://192.168.35.2/app/image/GUID
* {}