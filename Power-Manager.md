<p style='text-align: left; font-size:66% '> ProffieOS v6.7x009  </p> 

# **Power Manager**
---
## Overview
The power manager turns on and off the following **power domains**:
* Pixel blade
* Audio amplifier
* Audio booster
* SD Card
* Processor

The **power users** are firmware objects that require one ore more power domains to be active in order to operate. Power users request power and have each assigned a **timeout**, after which the power manager will consider that the user no longer needs power. Each power domain gets automatically turned off when no user needs it anymore, and once no user is requesting power the processor will go into deep sleep mode. 

The following ProffieOSx objects are registered as power users:
* :WS2811_Blade
* amplifier
* booster
* sdcard
* parser
* gyroscope
* prop

---
## Usage


##### 1. Inherit
A power user must inherit the **xPowerManagerClass** and override the following two functions:
```c++
virtual void xKillPower() // what to do when power domain goes off
virtual void xRestablishPower() // what to do when power domain goes on
```

##### 2. Set domain
Each power user must register to one or more power domains, selected through the 'PowerDomain' flags:
```c++
child_constructor () : xPowerManager(domain) {}  // set domain with constructor
// Use the following domain flags: pwr4_Pixel, pwr4_Audio, pwr4_SDCard, pwr4_CPU, pwr4_Motion
```

##### 3. Set timeout
Each power user has its own timeout, which can be set in milliseconds using either the constructor or a 'set' function:
```c++
child_constructor () : xPowerManager(domain, timeout) {}  // set timeout with constructor
child_object.setSHTime(timeout);    // set timeout with the 'set' function
```

##### 4. Request power
Each power user must request power often enough that it will not cause the power domain to timeout as long as it needs power. Power is requested by calling the function 'requestPower()':
```c++
child_object.requestPower();    // will have power until timeout
```

---
## Implementation
![Class diagram](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/RSX-Engineering/ProffieOSx/Core/pOSx67_common_xPowerManager_UMLclass.plantuml)


<!-- ```plantuml
@startuml
    !include pOSx67_common_xPowerManager_UMLclass.plantuml
    title __Class diagram__
    skinparam TitleFontSize 16
@enduml
``` -->

![Class diagram](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/RSX-Engineering/ProffieOSx/Core/pOSx67_common_xPowerManager_UMLseq.plantuml)

<!-- ```plantuml
@startuml
    !include pOSx67_common_xPowerManager_UMLseq.plantuml
    title __Sequence diagram__
    skinparam TitleFontSize 16
@enduml
``` -->


---
<p style='text-align: right; font-size:66% '> (C) RSX Engineering SRL. FileVer. 1.1 / Apr. 2023 </p> 


