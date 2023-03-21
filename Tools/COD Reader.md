<p style='text-align: left; font-size:66% '> ProffieOS v6.7x008  </p> 


# **COD Reader**

---
## Overview
The COD Reader is the firmware module that allows the board to read (and ocasionally overwrite) COD files. Those are binary files generated from human-readable/writeable XML files, that can contain any kind of data that the firmware might need to use. To create a COD file (on a computer):
1. Create / edit an XML file with the desired data fields - see [COD and XML files](COD-and-XML) for details. Make sure the IDs and handlers match the code expectations.
2. Convert the XML file to a COD file using the XML2COD converter available at ultraproffie.com, under "Advanced".
3. Copy the COD file on the board's SD card.

To use the data in the COD file, a piece of firmware must first match its Handler, which would then allow it to create a data type that can be directly fed with a binary copy of the COD entry. The firmware can perform this using xCodReader objects.

---
## Implementation
The main class of the COD Reader is __xCodReader__. It uses a __CodEntry__ union to store the data of a COD entry and an __xCodInterpreter__ object to make sense of the COD file. 'xCodInterpreter' provides some basic functionality but it is also an interface for version interpreters, which implement translations from specific versions of COD files.

More details on implementation in the static diagram below:


![Class diagram](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/RSX-Engineering/ProffieOSx/Tools/pOSx67_common_xCodReader_UMLclass.plantuml)



## Usage    
1. Declare a data variable to hold a COD entry in RAM:
```C++            
float data[40, 2];  // sample data object to hold a table of 40 x 2 floats
struct {            // sample data object to hold a structure made of a string and an integer
    char name[13];
    uint16_t value;
} __attribute__((packed)) data;
uint8_t data[1024]; // sample data object to hold a binary array of 1 kBytes
```
2. Open the COD file:
```C++
xCodReader reader;
reader.Open(filename); // returns a bool
```            
3. [ optional ] Search for an entry based on ID and get its properties. This might be required in order to check the handler and/or size, both accessible under 'reader.codProperties' once 'FindEntry' found the entry:

```C++
int8_t entry = reader.FindEntry(ID);    // -1 = read error, 0 = not found, 1 = table, 2 = struct, 3 = bin
```

4. Read an entry and copy its content to RAM:
```C++            
uint32_t sizeInBytes = reader.ReadEntry(ID, (uint8_t*)data, sizeof(data));
```

5. [optional] Overwrite an entry:
```C++            
int32_t bytesWritten = reader.OverwriteEntry(ID, (uint8_t*)data, sizeof(data));
```

6. Close the file:
```C++
reader.Close();  
```

---
<p style='text-align: right; font-size:66% '> (C) RSX Engineering SRL. FileVer. 1.4 / Jan. 2023 </p> 

