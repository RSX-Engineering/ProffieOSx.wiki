<p style='text-align: left; font-size:66% '> ProffieOS v6.7x007  </p>
 
# **xInterpolators**


---


## What they do


This sentence uses `$` delimiters to show math inline:  $\sqrt{3x-1}+(1+x)^2$

Interpolators allow calculations of $y=f(x)$, with function $f$ defined by a set of reference points: 
$$(x_0, y_0), (x_1, y_1), ... (x_N-1, y_N-1)$$ 
Several interpolators are implemented, optimized for various use cases:

* __*Transfer function (TF)*__: linear, uni-dimensional interpolation

* __*Look-up table (LUT)*__: linear, uni-dimensional interpolation on a scalable grid. Only the $ [y_0, y_1, ... y_N-1] $ reference values are provided, with $ [x_0, x_1, ... x_N-1] $  equally spaced in a range $ [Xmin, Xmax] $

* __*Real-time sequence (RTS)*__: linear, uni-dimensional, recursive interpolation. The recursive interpolation allows faster calculations but output values can be calculated only in a sequence: $ y(0), y(Ts), y(2 \cdot Ts), y(3 \cdot Ts), ... $, with $ Ts $ = sampling time. A RTS interpolator is designed for sampling a function defined by randomly-spaced reference points.


---
## Interpolation tables
All interpolators require at least two data points in order to run, and those can be provided programatically at initialization or can be read from the storage memory. Interpolation tables can be stored in binary COD files - see [COD and XML](common/COD_and_XML.md) for details. A COD file can store one or more tables, each identified by a numerical ID, and can have multiple lines and columns. The format of the COD entry holding an interpolation table is similar regardless of the type of interpolator, and must be constructor with the following format:

```xml
<InterpolatorTable BinOrder="48">  <!--! set BinOrder !-->
    <EntryType BinOrder="1" Format="char" value="t"/>    <!-- table -->
    <TableID BinOrder="2" Format="uint16"  value="2500" />  <!-- ID -->
    <TableHandler BinOrder="3" Format="uint16"  value="99" />    <!-- xInterpolator -->
    <TableSize BinOrder="4" Format="uint16"  sizeH="3" sizeV="2" />  <!-- sizeH = number of reference points -->
    <TableDataType BinOrder="5" Format="string" len="7" value="uint8"/>
    <TableData BinOrder="6" Format="uint8"> <!-- Transfer function should start at (0,0) and end at (255,255) -->
            <Row0  BinOrder="1" Format="uint8" val0="0" val1="128" val2="255"  />    <!-- X values -->
            <Row1  BinOrder="2" Format="uint8" val0="0" val1="128"  val2="255"  />    <!-- Y values -->
    </TableData>
</InterpolatorTable>
```



---
## Implementation
The base class for all interpolators is __xInterpolator__, which is inherited by the LUT, TF and RTS classes that implement the interpolator-specific calculations. xInterpolator is an abstract class so objects of this type cannot be directly created, only child objects. 

Interpolators are defined as templates of two data types:
* __REFT__ = reference type: the data type used to reprezent the reference points (interpolation table)
* __WORKT__ = working type: the data type used to calculate and output interpolated values

Unless specialized to handle specific combinations of REFT and WORKT, interpolator types must be chosen so that: $ WORKT$ can represent $ -REFT^2 $

```plantuml
@startuml
    !include pOSx67_common_xInterpolator_UMLClass.plantuml
    title __Class diagram__
    skinparam TitleFontSize 16
@enduml
```

---
## Usage
1. Create.
        
        TF transfer_function;
        LUT lockup_table(Xmin, Xmax);

2. Initialize.
    The reference points are assigned to an interpolator during initialization, using the Init() function. The reference points can be provided either from internal memory (RAM or Flash) or from a file stored on external memory (flash or SD), so there are two implementation of the Init() function. 
    The reference points can be un-assigned to an interpolator using the function .Free()

       .Init(data*, size); // takes 'size' values from internal memory, starting at address 'data'
       .Init(filename*, id, ram*, ramsize) // takes the reference values from file 'filename' and stores them in RAM at address 'ram'
       .Free()

3. Start.
    Starting an interpolator puts all the internal data in the initial state and allows running. Before .Start() or after .Reset(), the interpolator will not run any calculation.

        .Start()
        .Reset()

4. Optional speed-up.
    The calculation time can be reduced by pre-calculating and storing some data for all the reference points (for instance the slopes of all segments). This requires extra RAM that must be reserved externally.

        .SpeedUp(ram*, ramSize)

    Once .SpeedUp() successfully run on an interpolator, the pre-calculated values will be used by .Get() until the interpolator is un-initialized by .Free()

5. Calculate $ y=f(x) $

        .Get(x)


<p style='text-align: right; font-size:66% '> (C) RSX Engineering SRL. FileVer. 1.1 / Aug. 2022 </p>

