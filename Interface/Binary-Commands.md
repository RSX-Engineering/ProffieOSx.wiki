<p style='text-align: left; font-size:66% '> ProffieOS v6.7x010  </p> 


# **Binary Commands**

---
## Protocol Overview
To put the board in Binary Communication mode SEND following ASCII command: 
```
openSession\n
```
The board will respond with:
```
Opening Session…\n
```
 Wait > 500 ms and discard the bytes read, as other modules could begin status transmission on serial until the session is properly locked.

#### Protocol safety error layer
Every transaction of bytes in binary mode must be wrapped in this manner.

|	Dir	|	Field			|	Size [offset]	|	Description								|
|:-------:|-------------------|-------------------|-------------------------------------------|
|	&#x1F53B;	|	S_TransactionID	|	2 [0]			|	Transaction ID decided by the sender	|
|	&#x1F53B;	|	S_DataPacketLen	|	2 [2]			|	Size of DataPacket (max 1044)			|
|	&#x1F53B;	|	S_ErrorFlags	|	2 [4]			|	Error Flags								|
|	&#x1F53B;	|	S_DataPacket	|	N [6]			|	Command sent data						|
|	&#x1F53B;	|	S_CRC			|	4 [N+6]			|	CRC calculated from offset [0] : [N+6]	|
|		|					|					|											|
|	&#9650;	|	R_TransactionID	|	2 [0]			|	S_TransactionID							|
|	&#9650;	|	R_DataPacketLen	|	2 [2]			|	Size of DataPacket (max 1044)			|
|	&#9650;	|	R_ErrorFlags	|	2 [4]			|	Error Flags								|
|	&#9650;	|	R_DataPacket	|	N [6]			|	Command received data					|
|	&#9650;	|	R_CRC			|	4 [N+6]			|	CRC calculated from offset [0] : [N+6]	|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

#### Safety Layer Error Flags (16 bit field)

|	Bit	|	Error					|	Description																					|
|:-------:|---------------------------|-----------------------------------------------------------------------------------------------|
|	16	|	Header					|	Received < 6 bytes and could not determine how many bytes the packet should have and wait	|
|	15	|	Data Length				|	Incoming package with too many bytes														|
|	14	|	Received Data timeout	|	Timeout on received data																	|
|	13	|	CRC						|	Transaction corrupted, CRC32 does not match												|
|		|							|																								|

The following commands are available and represent the content of S_DataPacket for &#x1F53B; and R_DataPacket for &#9650; from the protocol safety layer.
	
##### Session Control Commands
* [Hello](#hello-command)
* [Unlock](#unlock-command)
* [Bye](#bye-command)

##### Device Control Commands 
* [Reset](#reset-command)	(Not implemented yet)	
* [Get Errors](#get-errors-command) (Not implemented yet)


##### Memory Management Commands
* [Info](#fyle-system-info-command)
* [Format](#format-command)	
* [Get Dir Files](#get-dir-files-command)	
* [Remove File/Folder](#remove-command)	
* [Remove Files](#remove-files-command)

##### Memory Access Commands
* [Open Read](#open-read-command)
* [File Read](#file-read-command)	
* [Open Write](#open-write-command)	
* [File Write](#file-write-command)
* [File Close](#file-close-command)
* [File CRC](#file-crc-command)

---
## Session Control Commands
 0x0_ Commands to control a binary communication session

### Hello Command
Gets device identification and initiates communication session	

|	Dir	|	Field			|	Size [offset]	|	Description								|
|:-------:|-------------------|-------------------|-------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x01									|
|		|					|					|											|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)		|
|	&#9650;	|	HardwareID		|	4 [1]			|	HW id :  bit 31-24  ( 8 bits , 0 – UltraProffie Zero , 1 – UltraProffie Lite)  Audio : bit 23- 20 (4 bits, 0 – 2W, 1 – 3W) Charger: bit 19- 17 (3 bits, 0 – None , 1 - 1A) Sensor: bit 16 – 14 (3 bits, 0 - LSM) Protection: bit 13 (1 bit,  0/1 ) CPU: bit 12-10(3 bit, 0- stm32l431c8) |
|	&#9650;	|	SerialNumber	|	4 [5]			|	Serial number (uint32)					|
|	&#9650;	|	ErrorCount		|	2 [9]			|	Number of errors logged in RAM			|
|	&#9650;	|	RxBufferSize	|	2 [11]			|	Size of receiver buffer [bytes]			|
|	&#9650;	|	TxBufferSize	|	2 [13]			|	Size of transmitter buffer [bytes]		|
|	&#9650;	|	LockState		|	1 [15]			|	1 = locked, 0 = unlocked				|
|	&#9650;	|	SysTick			|	4 [16]			|	System Tick								|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

### Unlock Command
Unlock communication session. Before receiving this, all commands except “Hello” and “Bye” are not executed

|	Dir	|	Field			|	Size [offset]	|	Description									|
|:-------:|-------------------|-------------------|-----------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x02										|
|	&#x1F53B;	|	Random			|	4 [1]			|	For future use, data sent is unused for now	|
|	&#x1F53B;	|	RandomCheck		|	4 [5]			|	For future use, data sent is unused for now	|
|		|					|					|												|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)			|
|	&#9650;	|	OldLockState	|	1 [1]			|	Lock state before command (1 / 0)			|
|	&#9650;	|	NewLockState	|	1 [2]			|	Lock state after command (1 / 0)			|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

### Bye Command
Ends communication session and resumes effects. To start a binary communication session, host will have to issue ”openSession” (ASCII) , “Hello” and “Unlock” commands.

|	Dir	|	Field			|	Size [offset]	|	Description								|
|:-------:|-------------------|-------------------|-------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x03									|
|		|					|					|											|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)		|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

---
## Device Commands
 0x2_ General device control commands

### Reset Command
!!! Not implemented yet
<br/>
Reset the board

|	Dir	|	Field			|	Size [offset]	|	Description								|
|:-------:|-------------------|-------------------|-------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x20									|
|		|					|					|											|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)		|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host
  
### Get Errors Command
!!! Not implemented yet
<br/>
Get errors - to be defined later, draft definition bellow

|	Dir	|	Field			|	Size [offset]	|	Description								|
|:-------:|-------------------|-------------------|-------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x21									|
|	&#x1F53B;	|	MaxErrors		|	2 [1]			|	Maximum number of errors to be reported (must fit the Tx buffer size: each error takes 5 bytes	|
|		|					|					|											|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)		|
|	&#9650;	|	RepErrors		|	2 [1]			|	Number of errors that are reported in the Errors field (≤ MaxErrors)	|
|	&#9650;	|	UnrepErrors		|	2 [3]			|	Number of errors that remain unreported = actual number of errors - RepErrors	|
|	&#9650;	|	Errors			|	0...5 \* RepErrors [5]	|	5 bytes per error: 4 bytes = SystemTick (number of [ms] from start); 1 byte = error code [Command Error Dictionary](#error_dictionary)	|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

---
## Memory Management Commands
 0x4_ Memory management commands

### File System Info Command
Returns File System information

|	Dir	|	Field			|	Size [offset]	|	Description										|
|:-------:|-------------------|-------------------|---------------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x40											|
|		|					|					|													|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)				|
|	&#9650;	|	InitialMounted	|	1 [1]			|	1 if disk was already mounted , 0 otherwise		|
|	&#9650;	|	Mounted			|	1 [2]			|	1 if disk mounted successfully, 0 otherwise		|
|	&#9650;	|	DiskSize		|	8 [3]			|	Disk size in bytes								|
|	&#9650;	|	UsedBytes		|	8 [11]			|	Used bytes from disk							|
|	&#9650;	|	BlockSize		|	8 [19]			|	Default 512										|
|	&#9650;	|	PageSize		|	8 [27]			|	Default 0										|
|	&#9650;	|	maxOpenFiles	|	8 [35]			|	Default 16 (we only use 1 open file at a time)	|
|	&#9650;	|	maxPathLen		|	8 [43]			|	Max path length (default 256)					|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

### Format Command
Format disk (storage memory)

|	Dir	|	Field			|	Size [offset]	|	Description										|
|:-------:|-------------------|-------------------|---------------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x41											|
|		|					|					|													|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)				|
|	&#9650;	|	Result			|	1 [1]			|	0 success, error otherwise						|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host
   
### Get Dir Files Command
Return the folders and files from received path, a null terminated string (e.g. path = “/\0” returns the folders and files from root path; path = “default\0” returns the files and folders from "default" folder)

|	Dir	|	Field			|	Size [offset]	|	Description												|
|:-------:|-------------------|-------------------|-----------------------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x42													|
|	&#x1F53B;	|	PageNr			|	1 [1]			|	Default 1, if page is out of range returns first page	|
|	&#x1F53B;	|	Path			|	n [2]			|	Null terminated string path (n - size of path string, max 256 bytes)	|
|		|					|					|															|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)						|
|	&#9650;	|	PageNr			|	1 [1]			|	Returned page number (can be different from requested - if requested out of range)	|
|	&#9650;	|	TotalPages		|	1 [2]			|	Number of total pages									|
|	&#9650;	|	NrOfEntries		|	1 [3]			|	Number of entries returned (on current page)			|
|	&#9650;	|	Name			|	n [4]			|	Name of file/folder null terminated (\0)				|
|	&#9650;	|	Attribute		|	1 [4+n]			|	Attribute flags for entry (READONLY 0x01; HIDDEN 0x02; SYSTEM 0x04; VOLUME 0x08; DIR/Folder 0x10; ARC/File  0x20)	|
|	&#9650;	|	Size			|	4 [5+n]			|	File/folder size in bytes (folder size is reported as 0)	|
|	&#9650;	|	...				|	...				|	...														|
|	&#9650;	|	Name			|	nx [4 + (nN + 5) \* (NrOfEntries - 1)]	|	- each entry occupies a different nN size for name (null terminated), 1 attribute and 4 size bytes ...	|
|	&#9650;	|	Attribute		|	1 [...]			|	...														|
|	&#9650;	|	Size			|	4 [...]			|	...														|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

### Remove Command
Deletes a file or an empty folder (folder must be empty to remove; first remove its children, then the folder)

|	Dir	|	Field			|	Size [offset]	|	Description												|
|:-------:|-------------------|-------------------|-----------------------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x43													|
|	&#x1F53B;	|	Path			|	n [1]			|	Null terminated string path (n - size of path string, max 256 bytes)	|
|		|					|					|															|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)						|
|	&#9650;	|	Result			|	1 [1]			|	1 success, 0 fail										|
|	&#9650;	|	Attribute		|	1 [2]			|	Attribute flags of deleted path file/folder (READONLY 0x01; HIDDEN 0x02; SYSTEM 0x04; VOLUME 0x08; DIR/Folder 0x10; ARC/File  0x20)	|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

### Remove Files Command
Deletes all files from a folder (first level only, no recursion)

|	Dir	|	Field			|	Size [offset]	|	Description												|
|:-------:|-------------------|-------------------|-----------------------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x43													|
|	&#x1F53B;	|	Path			|	n [1]			|	Null terminated string path (n - size of path string, max 256 bytes)	|
|		|					|					|															|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)						|
|	&#9650;	|	NrFiles			|	2 [1]			|	Number of removed/deleted files							|
|	&#9650;	|	Result			|	1 [3]			|	1 success, 0 fail										|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

---
## Memory Access Commands
 0x5_ Memory access commands

### Open Read Command
Open a file for reading

|	Dir	|	Field			|	Size [offset]	|	Description										|
|:-------:|-------------------|-------------------|---------------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x50											|
|	&#x1F53B;	|	Path			|	n [1]			|	Null terminated string path (n - size of path string, max 256 bytes; e.g. "defaultFont/blast01.waw\0")	|
|		|					|					|													|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)				|
|	&#9650;	|	FileSize		|	4 [1]			|	File size in bytes								|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

### File Read Command
Read from an opened for reading file 

|	Dir	|	Field			|	Size [offset]	|	Description										|
|:-------:|-------------------|-------------------|---------------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x53											|
|	&#x1F53B;	|	NrReqBytes		|	2 [1]			|	Number of requested bytes to be read from the current offset (currently max 1024)	|
|	&#x1F53B;	|	OffsetInFile	|	4 [3]			|	Relative offset in current file from where to read	|
|		|					|					|													|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)				|
|	&#9650;	|	NrReadBytes		|	2 [1]			|	Number of bytes read							|
|	&#9650;	|	CurrentOffset	|	4 [3]			|	Current file position reached after read command	|
|	&#9650;	|	DataContent		|	NrReadBytes [7]	|	Actual file data content						|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

### Open Write Command
Open a file for writing, if it doesn't exist it creates it and it’s necessary path (e.g. path = “defaultFont/blast01.wav” creates a folder named "defaultFont" and in it creates a file named "blast01.wav")

|	Dir	|	Field			|	Size [offset]	|	Description										|
|:-------:|-------------------|-------------------|---------------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x51											|
|	&#x1F53B;	|	Path			|	n [1]			|	Null terminated string path (n - size of path string, max 256 bytes; e.g. "defaultFont/blast01.waw\0")	|
|		|					|					|													|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)				|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

### File Write Command
Write data content in an opened for write file

|	Dir	|	Field			|	Size [offset]	|	Description										|
|:-------:|-------------------|-------------------|---------------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x52											|
|	&#x1F53B;	|	OffsetInFile	|	4 [1]			|	Relative offset where to write in current file (set to 0xFFFFFFFF to ignore the offset and write at current offset)	|
|	&#x1F53B;	|	NrBytesToWrite	|	2 [5]			|	Number of bytes to write (currently max 1024)	|
|	&#x1F53B;	|	DataContent		|	NrBytesToWrite [7]	|	Actual data content to write to file		|
|		|					|					|													|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)				|
|	&#9650;	|	CurrentOffset	|	4 [1]			|	Current file position reached after the write operation	|
|	&#9650;	|	NrBytesWritten	|	2 [5]			|	Actual number of written bytes					|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host


### File Close Command
Close currently opened file (for write or for read)

|	Dir	|	Field			|	Size [offset]	|	Description										|
|:-------:|-------------------|-------------------|---------------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x54											|
|		|					|					|													|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)				|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

### File CRC Command
Calculate CRC32 of a file; does not require the file to be opened 

|	Dir	|	Field			|	Size [offset]	|	Description										|
|:-------:|-------------------|-------------------|---------------------------------------------------|
|	&#x1F53B;	|	CommandID		|	1 [0]			|	0x55											|
|	&#x1F53B;	|	Path			|	n [1]			|	Null terminated string path (n - size of path string, max 256 bytes; e.g. "defaultFont/blast01.waw\0")	|
|		|					|					|													|
|	&#9650;	|	Error			|	1 [0]			|	Command [error](#error-dictionary)				|
|	&#9650;	|	CRC32			|	4 [1]			|	Calculated CRC32								|

Dir: &#x1F53B; \= Host to Board. &#9650; \= Board to Host

---
## Error Dictionary
(work in progress)

|	Value	|  			 Error				|	Description 		                                                                                                                                                                                                                                                                   	|
|:-----------:|-------------------------------|-----------------------------------------------------------------------------------------------|
|	0x00	|	trOK						|	All good – transaction OK																	|
|	0x01	|	trOpenFirst					|	A read or write command was issued without previously opening a file for writing or reading	|
|	0x02	|	trAlreadyOpen				|	A file is currently opened																	|
|	0x03	|	trNothingToClose			|	A close file operation was initiated, but there is no opened file							|
|	0x04	|	trPathAttillegalOperation	|	Illegal operation, can not make requested operation on path attribute (ex : trying to list/remove all files and the path is not a folder; trying to remove a path and the path is not a file or a folder)	|
|	0x05	|	trPathNotFound				|	Received Path not found																		|
|			|								|																								|
|	0xFD	|	trLocked					|	Session is locked, need to unlock first														|
|	0xFE	|	trUnknown					|	Unknown Command																				|
|	0xFF	|	trFail						|	Command execution failed																	|
|			|								|																								|
---
<p style='text-align: right; font-size:66% '> (C) RSX Engineering SRL. FileVer. 1.1 / Apr. 2023 </p> 