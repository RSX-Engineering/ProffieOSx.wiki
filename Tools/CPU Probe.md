<p style='text-align: left; font-size:66% '> ProffieOS v6.7x007  </p> 

# **CPU Probe**
---
## What it does 
The xProbe class extends the functionality of ScopedCycleCounter and LoopCounter, by measuring for each probed task:
* Call frequency
* Execution time
* CPU usage

## Usage
1. Create a static probe.
        
        xProbe myProbe;
2. At the start of the probed task, create a ScopedCycleCounter and assign it to the probe. Make sure the cycle counter gets destroyed at the end of the probed task.

        myTask {
            ScopedCycleCounter cc(myProbe);
            // ... do task ...
        }
3. Print a report at STDOUT.

        myProbe.Print(DoWhatToProbe::print_frequency);
        myProbe.Print(DoWhatToProbe::print_duration);
        myProbe.Print(DoWhatToProbe::print_cpu_usage);


## Implementation
* #### Files
    * *\common\xProbe.h*
* #### Defines
     * *X_PROBE_CPU* - Enable CPU probes. If undefined, xProbe functionality and "top" command are not implemented. 
* #### Overwrites
    * *ScopedCycleCounter*
    * *LoopCounter*
* #### Adds
    * *xProbe* 
    * *xRange* - range statistics on a stream of numbers

<br>
## Details

![Class diagrama](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://https://raw.githubusercontent.com/wiki/RSX-Engineering/ProffieOSx/Tools/pOSx65_common_xProbe_UMLclass.plantuml)


![Class diagram](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/RSX-Engineering/ProffieOSx/Tools/pOSx65_common_xProbe_UMLseq.plantuml)

---
<p style='text-align: right; font-size:66% '> (C) RSX Engineering SRL. FileVer. 1.1 / Aug. 2022 </p> 


