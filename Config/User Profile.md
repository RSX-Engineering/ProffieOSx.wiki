<p style='text-align: left; font-size:66% '> ProffieOS v6.7x010  </p> 


# *User Profile*

---
## Overview
The user profile specifies the operating parameters that are under the full control of the saber user:
* Sound volume
* Blade brightness
* Blade color
* Motion sensitivities
* Presets and current preset


The user profile is defined by the __profile.cod__ file - see [COD and XML files](COD-and-XML) for details. This file can be generated from a human-readable XML file converted into a COD file using the 'Advanced' section on ultraproffie.com, but this is the hard way. The easy way is to let UltraProffie Launcher, the software interface hosted on ultraproffie.com, to manipulate the profile file. UltraProffie Launcher only runs on Google Chrome.

---
## Profile files
The main profile file is **profile.cod**, which uses two types of entries:
* __PresetsTable__ is a table that specifies a list of presets and for each a color variation. The profile file can store any number of such preset tables, but only the one referenced by the profile entry will be the **active table**, the table presets that the profile is currently using.
* __Profile__ specifies the active presets table, current preset and all the other user parameters listed above

The structure of profile files is illustrated by the diagram below:

![Class diagram](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/RSX-Engineering/ProffieOSx/Config/profile01.plantuml)

The presets used by any profile must be defined in the Presets Library file: **presets.cod**. This file can contain any number of entries, each being a structure that defines a preset by:
* Name
* Sound font = the name of a folder  in the storage memory (SD or internal flash)
* Sound track = the name of a WAV file  in the 'tracks' folder
* Up to 6 blade styles

There are up to 6 style slots assigned to each preset because that's the theoretical maximum number of blades that UltraProffie can support (4 single-channel analog LEDs + 2 pixel blades), but in most cases only one or two blades will be used. Since user profiles are designed to be agnostic to install configuration, the actual number and type of blades is unknown as far as the profile definition is concerned, so there's no direct correspondence between the styles defined in presets.cod and the blades defined in install.cod (see [Install Configuration](Install-Configuration) for details). The style-to-blade allocation is done at install time based on the following rules:


1. Each blade gets a style. If no style specified by the preset can be assigned to a blade, it will get a default style.
2. Each style can be assigned to any number of blades, including none.
3. <mark>Each blade gets the first least used compatible style specified by the preset.</mark>



The COD entries used by the profile file are detailed below:
* __Profile__ - at startup the profile entry with the smallest ID found in **profile.cod** will be automatically applied.
```xml
<Profile BinOrder="?">
    <EntryType BinOrder="1" Format="char" value="s"/>
    <StructID BinOrder="2" Format="uint16" value="1"/>
    <StructHandler BinOrder="3" Format="uint16" value="12"/>
    <StructSize BinOrder="4" Format="uint16" value="19"/>
    <Volume BinOrder="5" Format="uint16" value="65535"/>
    <StealthVolume BinOrder="6" Format="uint16" value="3609"/>
    <Brightness BinOrder="7" Format="uint16" value="65535"/>
    <StealthBrightness BinOrder="8" Format="uint16" value="3343"/>
    <MasterSensitivity BinOrder="9" Format="uint8" value="128"/>
    <SwingSensitivity BinOrder="10" Format="uint8" value="150"/>
    <ClashSensitivity BinOrder="11" Format="uint8" value="128"/>
    <StabSensitivity BinOrder="12" Format="uint8" value="128"/>
    <ShakeSensitivity BinOrder="13" Format="uint8" value="160"/>
    <TapSensitivity BinOrder="14" Format="uint8" value="128"/>
    <TwistSensitivity BinOrder="15" Format="uint8" value="128"/>
    <MenuSensitivity BinOrder="16" Format="uint8" value="140"/>
    <ActivePresets BinOrder="17" Format="uint16" value="11"/>
    <CurrentPreset BinOrder="18" Format="uint8" value="1"/>
  </Profile>
```

* __PresetsTable__ - a collection of presets and their current color variation. The presets themselves are defined in the Presets Library file **presets.cod**, the presets table only references them by ID. The profile file can store any number of preset tables, but only one will be active: the one referenced by the preset entry above.
```xml
  <PresetsTable BinOrder="?">
    <EntryType BinOrder="1" Format="char" value="t"/>
    <TableID BinOrder="2" Format="uint16" value="11"/>
    <TableHandler BinOrder="3" Format="uint16" value="14"/>
    <TableSize BinOrder="4" Format="uint16" sizeH="5" sizeV="2"/>
    <TableDataType BinOrder="5" Format="string" value="uint16" len="7"/>
    <TableData BinOrder="6" >
      <PresetID BinOrder="1" Format="uint16" val01="6501" val02="6502" val03="6503" val04="6504" val05="6505"/>
      <ColorVariation BinOrder="2" Format="uint16" val01="10100" val02="0" val03="14357" val04="912" val05="11519"/>
    </TableData>
  </PresetsTable>
```

* __Preset__ - defines a single preset. The Preset Library file **presets.cod** can store any number of preset entries, but only the ones referenced by the active presets table will actually be used.
```xml
  <Preset BinOrder="?">
    <EntryType BinOrder="1" Format="char" len="1" val="s"/>
    <StructID BinOrder="2" Format="uint16" len="1" val="6501"/>
    <StructHandler BinOrder="3" Format="uint16" len="1" val="13"/>
    <StructSize BinOrder="4" Format="uint16" len="1" val="150"/>
    <Name BinOrder="5" Format="string" len="16" val="Father and Son"/>
    <Font BinOrder="6" Format="string" len="16" val="Luke ROTJ"/>
    <Track BinOrder="7" Format="string" len="22" val="tracks/vad1.wav"/>
    <StyleName BinOrder="8" Format="string" len="16" val1="Preset Simple" val2="UltraSaber" val3="" val4="" val5="" val6=""/>
  </Preset>
```
---
## Implementation

The user profile data is stored by the static global object **userProfile**, which is initialized at boot from COD files by the function **SetUserProfile()**, then this object is used throughout the entire code to get the current profile settings. Entries in profile.cod can be overwritten by the function **WriteUSerProfile()**, to account for changes made through the on-board controls. 




![Class diagram](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/RSX-Engineering/ProffieOSx/Config/profile02.plantuml)



Blades, presets and styles are allocated dinamically at runtime, based on information found in COD files. Presets are stored permanently by the **presets** vector, which is initialized at boot. Styles are structurally defined by **styles**, which is an array of style descriptors, memory is allocated for styles only when the preset is changed. 

The static diagram of the code section that handles presets and styles is illustrated below. For details about blade allocation, see [Install Configuration](Install-Configuration). 


![Class diagram](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/RSX-Engineering/ProffieOSx/Config/pOSx67_config_xProfile_UMLclass.plantuml)


The user profile is applied at boot time by the function _SetUserProfile()_, which implements the procedure illustrated below. If diagnose mode is enabled at compile time, this function will report at boot every step and eventual errors, through the serial terminal. 



![Class diagram](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/RSX-Engineering/ProffieOSx/Config/pOSx67_config_xProfile_UMLseq.plantuml)

---
<p style='text-align: right; font-size:66% '> (C) RSX Engineering SRL. FileVer. 1.2 / Apr. 2023 </p> 

