<p style='text-align: left; font-size:66% '> ProffieOS v6.7x008  </p> 


# **COD and XML files**
---

## What they do
__COD (content-oblivious data)__ files are are __binary__ files that can store any kind of data and are computationaly-cheap for the board processor. They are generated programatically from XML files and are oblivious to content: they can store any kind of data in binary format, regardless whether it represents calibration values, configuration settings or even sounds or pictures. 

A COD file can contain any number of __entries__ of the following types:
* Variable-size, one- or two-dimensional, __table__
* Fixed-size data __structure__
* Fixed-size __binary array__

COD entries are matched with the code using an __ID__ and a __Handler__. If you look at a COD file as a box full of letters and each letter is an entry, the handler is the recepient's address and the ID is the sender's name. The handler specifies which part of firmware is the entry addressed to, and the ID describes the data itself.



```plantuml
@startuml
    hide class circle
    skinparam linetype ortho
    package "file.XML" as XML {
      rectangle entries {
        
      }
      rectangle header {
        
      }
    }
    package "file.COD" as COD {
      class bin {
          ID : uint16
          Handler : uint16
          Size : uint32
          CRC32 : uint32
          ..
          ...
          binary data
          ...
      }      
        class struct {
          ID : uint16
          Handler : uint16
          Size : uint16
          ..
          ...
          struct fields
          ...
      }
      class table {
          ID : uint16
          Handler : uint16
          Size[2] : uint16
          Type : enum
          ..
          ...
          table data
          ...
      }
      table -[hidden]r-> struct
      struct -[hidden]r-> bin
      note left of table::type #AliceBlue
        <u>supported types: 
        double , float,
        uint8, int8,
        uint16, int16,
        uint32, int32
      end note
    }
    XML -[bold]d->  COD 
    
    
    package RAM {
      rectangle array {
      }
      rectangle structure {        
      }
      rectangle "byte array" as byteArray {        
      }
      array -[hidden]r-> structure
      structure -[hidden]r-> byteArray
      table .d.> array
      struct .d.> structure
      bin .d.> byteArray



    }
    COD -[bold]d->  "codReader      " RAM 

@enduml
```

The XML file is human-writable or it can be generated programatically by automation tools. It is only used as input for the COD file, and __only the COD file is used directly by the board__. XMLs compliant to the format detailed in the following paragraph can be converted into COD files using the XML2COD converter available at ultraproffie.com, under "Advanced".


---
## The XML file
The XML file defines one or more entries to be included in a COD file. Each entry is either a table or a struct and is identified by the ID and Handler. To be successfully converted to a COD file, the XML file must follow the format below:


```xml
<CODsource>
  <!-- Header -->
  <FileID BinOrder="1" Format="string"  len="8" value="cod_v03"/> <!-- Do not change -->
  <NrOfEntries BinOrder="2" Format="uint8"  value="2"/> <!-- Total number of tables & structs in this file -->
 
  <!-- Table  -->
  <Table BinOrder="3">
    <EntryType BinOrder="1" Format="char" value="t"/> <!-- 't'=table, 's'=struct -->
    <ID BinOrder="2" Format="uint16"  value="98"/> <!-- Unique in file, over all entries -->
    <Handler BinOrder="3" Format="uint16"  value="0"/> <!-- Application specific -->
    <Size BinOrder="4" Format="uint16"  sizeH="6" sizeV="2"  /> <!-- Horizontal and vertical size -->
    <Type BinOrder="5" Format="string" len="7" value="uint8"/>      <!-- "double" , "float", "uint8", "uint16", "uint32", "int8", "int16", "int32"  -->
    <TableData BinOrder="6" Format="uint8"> <!-- Table data, row-by-row -->
        <Row0 BinOrder="1" Format="uint8"  val00="3" val01="13" val02="15" val03="20" val04="40" val05="53" /> 
        <Row1 BinOrder="2" Format="uint8" val00="10" val01="20" val02="20" val03="19" val04="50" val05="0" /> 
    </TableData>
  </Table>
 
  <!-- Struct -->
  <Struct BinOrder="4">
    <EntryType BinOrder="1" Format="char" value="s"/> <!-- 't'=table, 's'=struct -->
    <ID BinOrder="2" Format="uint16"  value="7"/> <!-- unique in file, over all entries -->
    <Handler BinOrder="3" Format="uint16"  value="0"/> <!-- Application specific -->
    <Size BinOrder="4" Format="uint16"  value="18" /> <!-- number of BYTES in struct fields -->
    <Field1 BinOrder="5" Format="uint8"  value="0"/> <!-- struct field #1: 8-bit integer -->
    <Field2 BinOrder="6" Format="float"  value="1.23"/> <!-- struct field #2: float -->
    <Field3 BinOrder="7" Format="string" len="20"  value="string_entry"/>  <!-- struct field #3: 20-character string -->     
  </Struct>

</CODsource>
```

##### Notes:
* __ID__ must be unique in file. Entries are searched in a COD file based on ID so a COD file with duplicated IDs is invalid, even if those would have different handlers.
* __Handler__ must be unique in firmware. A handler identifies the intended usage of the data provided by the entry. It is entirely the responsibility of the board's firmware to match the data, handler and code; the COD file just transports this information but does not manage it in any other way.
* A file can contain up to 65535 entries of any type
* A table can contain up to 65535 rows and 65535 columns of integers or floats
* A struct can contain up to 65535 fields, each being a single number, a null-terminated string or a fixed-size array.
* A table cannot contain structs. A struct cannot contain tables.


---
## The COD file
The COD file is generated by concatenating the binary representations of each field of each entry in the XML file, ordered and formatted according to the __BinOrder__ and __Format__ specifications. This ensures minimal data overhead in the COD file, but no self-contained addressing or interpretting information, so the firmware must rely on the Handler to make sure a particular entry in a COD file is formatted as expected. 

The conversion report below, which was generated by ultraproffie.com's XML2COD converter, illustrates the representation of the XML file above as a COD file.

```
CODsource:  (uint8[0]) -> 
  FileID: 636f645f76303200 (string[8]) -> cod_v02
  NrOfEntries: 02 (uint8[1]) -> 2
  Table:  (uint8[0]) -> 
    EntryType: 74 (char[1]) -> t
    ID: 6200 (uint16[1]) -> 98
    Handler: 0000 (uint16[1]) -> 0
    Size: 06000200 (uint16[2]) -> 6,2
    Type: 75696e74380000 (string[7]) -> uint8
    TableData:  (uint8[0]) -> 
      Row0: 030d0f142835 (uint8[6]) -> 3,13,15,20,40,53
      Row1: 0a1414133200 (uint8[6]) -> 10,20,20,19,50,0
  Struct:  (uint8[0]) -> 
    EntryType: 73 (char[1]) -> s
    ID: 0700 (uint16[1]) -> 7
    Handler: 0000 (uint16[1]) -> 0
    Size: 1200 (uint16[1]) -> 18
    Field1: 00 (uint8[1]) -> 0
    Field2: a4709d3f (float[1]) -> 1.2300000190734863
    Field3: 737472696e675f656e7472790000000000000000 (string[20]) -> string_entry
  CRC32ST_BYTE: 768bf3bf (uint32[1]) -> 3220409206



 HEX raw output bellow: 

636f645f763032000274620000000600020075696e74380000030d0f1428350a14141332007307000000120000a4709d3f737472696e675f656e7472790000000000000000000000768bf3bf
```

The entries of a COD file are searched sequentially and the data is extracted by mapping the binary entries to pre-defined arrays or data structures in firmware. This allows fast extraction of structured data with no need for parsing or numeric conversion, so COD files can handle large amounts of data without a significant performance penalty. More details about using COD files in firmware can be found in the [COD Reader](codReader.md) paragraph.


---
<p style='text-align: right; font-size:66% '> (C) RSX Engineering SRL. FileVer. 1.2 / Jan. 2023 </p> 

