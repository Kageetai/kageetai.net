---
created: 2026-12-22T15:47+01:00
changed: 2026-12-23T17:16+01:00
image: "[android-usb-tethering-cover.png](./attachments/android-usb-tethering-cover.png)"
summary: Getting USB tethering from a Samsung Android phone to work on an Apple Silicon Mac with a free driver.
tags:
  - TodayILearned
publish: true
published: 2026-12-23
---
I have a few days to gap without internet at home, due to a mishap when changing Internet Provider. So even just thinking about these days coming up gives me the jitters. What options are there to make this time as little trauma inducing as possible?  
First thing coming to mind was using my phones mobile internet, the risk of entirely using up my data plan aside.  
The Wifi hotspot is the obvious option of course, but I wanted to try using USB tethering for a more stable connection.  
So I plugged my Samsung phone into my MacBook and enabled USB tethering. As soon as I turned off Wi-Fi on the Mac, the internet connection disappeared though.  
It turns out my phone uses **RNDIS**, a USB networking protocol that Mac OS doesn't support natively, typical Apple not wanting to play with the others. Google Pixel phones starting with the Pixel 6 (2021) use **CDC-NCM**, which macOS supports natively. Android has supported both protocols since 2021, and manufacturers choose which one their firmware uses. Samsung still ships RNDIS on recent models such as the Galaxy S25 and Z Fold6.  
  
## The Fix  
  
[usb-android-tethering](https://github.com/frosty-universe/usb-android-tethering) is a free, open-source userspace driver for modern macOS and Apple Silicon. It creates an Ethernet interface using a virtual Ethernet pair and works without disabling SIP.  
  
```sh  
brew install frosty-universe/usb-android-tethering/usb-android-tethering  
sudo usb-android-tethering install  
```  
  
Plug in the phone, enable USB tethering on Android and check the connection:  
  
```sh  
usb-android-tethering status  
```  
  
This worked on my MacBook. The connection appears as an Ethernet service, and the background daemon reconnects automatically whenever I plug in the phone with USB tethering enabled.  
  
## Idle Resource Usage  
  
I rarely need USB tethering, so I measured the background process after unplugging my phone. With version `0.2.0` on macOS 27.3.1, it used **0.0% CPU** across three samples and about **3.2 MB of memory footprint**. The daemon stays running while waiting for the phone, so leaving it enabled seems reasonable.  
  
For occasional manual use, the alternative is to remove the automatic service and start the driver when needed:  
  
```sh  
sudo usb-android-tethering uninstall  
sudo usb-android-tethering run --once  
```  
  
`--once` exits after disconnecting the phone.  
  
## Alternatives  
  
- [ReRNDIS](https://github.com/JellyBrick/ReRNDIS) – another free, open-source userspace driver with an optional menu bar app. It requires macOS 15+ and its network interface is hidden from System Settings → Network.  
- [RNDISaurus](https://github.com/alessionossa/RNDISaurus) – paid Mac App Store app with a native DriverKit extension and an open-source driver.  
  
I chose `usb-android-tethering` because its developer had tested Samsung phones, Homebrew makes installation and updates easy, and macOS handles DHCP, DNS and routing through a standard network service. Its virtual Ethernet interface is also designed to work with VPN clients. ReRNDIS is an interesting option if I want a graphical menu bar app.  
  
The main trade-offs with `usb-android-tethering` are a privileged daemon and IPv4-only networking.  
  
## Sources  
  
- [Android USB tethering configuration](https://android.googlesource.com/platform/packages/modules/Connectivity/+/67bf9b5654)  
- [Pixel compatibility](https://support.speedify.com/article/415-tether-android-mac-usb)  
- [RNDIS device tests](https://github.com/stlk0/rndis-tether)  
