<p style='text-align: left; font-size:66% '> ProffieOS v6.7x010  </p> 

# **Proffie OSx**

---
## What is it?
ProffieOSx is a customized version of ProffieOS. If you're not familiar with ProffieOS you might want to check the [ProffieOS Documentation](https://pod.hubbe.net/) first. 
Although ProffieOSx relies heavily on ProffieOS, not all the features of OS are compatible with OSx and most of what's documented about OS is obsolete under OSx. This documentation covers mainly the OSx alterations of ProffieOS.
##### OSx Alterations:
- __Runtime configuration__: blades, presets, motion sensitivities... are all defined by files instead of code. This allows remote configuration without the need to rewrite the firmware. Styles are still defined in firmware (for now), so editing the style library still requires a firmware overwrite.
- __UltraSaber Prop__: this is the default prop of ProffieOSx and features stealth mode, single-button saber controls with on-board menus and updated persistent effects.
- __On-board Menus__: general purpose ticking and scrolling menu based on twist gestures. 
- __Colorimetric LED Driver__: a full replacement of ProffieOS's PWM driver, allowing colorimetric control of analog LEDs.
- __Power Manager__: handles peripheral power requests and allows sub-milliamper deep sleep with context preservation, eliminating the need for any hardware power switch.
- __Extended Interface__: extends ASCII commands set and introduces binary communication, allowing high data rate transfers.



---
## How to install
1. Prepare the [ProffieOS setup](https://pod.hubbe.net/proffieboard-setup.html).
2. Open Arduino, go to 'Preferences' and add the following Board Manager URL: https://ultraproffie.com/package_ultraproffie_index.json 
3. Go to 'Boards Manager' and install the 'UltraProffie' package.
4. Download the [ProffieOSx source code](https://github.com/RSX-Engineering/ProffieOSx) and open ProffieOS.ino.
5. Select the appropriate board in Ardunio. Make sure that the selected operating system is ProffieOSx.
6. Verify and upload as usual. 
6. Copy the [board files](https://ultraproffie.com/pages/board_files), as well as any sound fonts and tracks you want, to the SD card. If your board is not equipped with an SD card, go to [ultraproffie.com](https://ultraproffie.com/), connect via USB and use 'Restore factory defaults' and 'Write font'.


---
## Firmware Documentation

##### Supported Hardware
* [UltraProffie Zero](UltraProffie-Zero) 
* [UltraProffie Lite](UltraProffie-Lite) 
* [Proffieboard V2](https://fredrik.hubbe.net/lightsaber/v5/board22.html) 

##### Core
* [COD and XML files](COD-and-XML) 
* [Analog LEDs](Analog-LEDs) 
* [Power Manager](Power-Manager) (coming soon)



##### Config
* [Board Configuration](Board-Configuration) (coming soon)
* [Install Configuration](Install-Configuration) 
* [User Profile](User-Profile) (coming soon)


##### Prop
* [Twist & Tick Menu](Twist-&-Tick-Menu) (coming soon)
* [UltraSaber Prop](UltraSaber-Prop) (coming soon)


##### Interface
* [ASCII Commands](ASCII-Commands) 
* [Binary Commands](Binary-Commands) (coming soon)


##### Common Tools
* [COD Reader](COD-Reader) 
* [Interpolators](Interpolators) 
* [CPU Probes](CPU-Probe) 
* [Developer's Setup](Dev-Setup)(coming soon)




---
<p style='text-align: right; font-size:66% '> (C) RSX Engineering SRL. FileVer. 1.2 / March 2023 </p> 
