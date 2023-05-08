## Overview
The FMV application is used to create and visualise FRAM models and stores all of the data in a text file with a ‘.xfmv’ file extension, using a standard XML format.

The data files can be viewed using a text editor or imported by any program that reads XML data.

The XML structure has four hierarchical levels:
1. The **First level**, or ‘root’, sits within an `<FM>` tag.
2. The **Second level** contains the following ten sections (described in detail further on):

   `<Functions>`
   `<Controls>`
   `<Inputs>`
   `<Outputs>`
   `<Preconditions>`
   `<Resources>`
   `<Times>`
   `<Aspects>`
   `<Playbacks>`
   `<Groups>`

   There is only one of each of these second level sections within any given data file.

3. Each of the ten sections above can contain any number of **Third level** tags that represent the elements of that section. For example, individual Functions in the FMV model are nested within the `<Functions>` tags, each having its own `<Function>` tag at the third level. 

   The next six sections are for the FMV model’s six Aspect types. Each `<Input>` tag is nested within the `<Inputs>` tag, and so on.

   (In the sample data file at the end of this document, there are three Functions shown within the `<Functions>` tag and two Inputs shown within the `<Inputs>` tag. The `<Outputs>` section only has one element, and so on.)

   `<Aspects><Aspect>` is used to save general data about the display of the model on screen, and specific data about couplings, such as the location of a label that has been moved manually.

   `<Playbacks><Playback>` saves information for the Playback animation functionality.

   `<Groups><Group>` saves information for the grouping functionality (currently used in the FMV-Pro desktop version).
4. The **Fourth level** contains data specific to the elements within each third level including fields and attributes, described in more detail in the following chapters.

## Functions
To explain the XML structure and terminology used in the examples, consider a single Function example from the sample data:  
```
<FM>
  <Functions colour_t0="-1" colour_t2="0.5" colour_t4="2" c_t0_value="0x40cfff" c_t4_value="0xf00000">  
    <Function fnStyle="0" Tp="1" Pp="0" x="50" y="200" style="white" color="16777215" fnType="2">  
      <IDNr>0</IDNr>  
       <FunctionType>0</FunctionType>  
      <IDName>This is my Name</IDName>  
      <Description>This Function is designed to function</Description>  
      <metadata>
        <KeyName1>0</KeyName1>
        <Another_Key_2 active="true" equation="3+1">4</Another_Key_2>
      </metadata>
    </Function>  
  </Functions>
</FM>
```
The second level `Functions` is shown with five attributes (`colour_t0` and so on). These are properties that apply generally to all Functions and will be described under the sub-heading **Settings**. Depending on the version and functionality used, these settings may not be present in any given data file.

The third level `Function` is contained within the second level `Functions` section. The `Function` has five data **Fields** at the Fourth level, `IDNr`, `FunctionType`, `IDName`, `Description` and `metadata`. The data for these fields is contained between the opening and closing tags of the field, for example, the data for `<IDNr>0</IDNr>` is `0`.

The `Function` has eight **Attributes** that are contained within the `Function` opening tag, such as `fnStyle` and `color`. In general, attributes describe properties and data is more results orientated. Explanations for the Settings, Fields and Attributes follows.

### Settings
`colour_t0` `colour_t1` `colour_t2` `colour_t3` `colour_t4`  
`c_t0_value` `c_t2_value` `c_t4_value`  
`colour_p0` `colour_p1` `colour_p2` `colour_p3` `colour_p4`  
`c_p0_value` `c_p2_value` `c_p4_value`  
`tracer_t`  `tracer_p`
> Used to store the settings for the colour bands displayed on Functions during an FMI interpretation that uses Metadata and equations.  
> ⚠️ Used by the FMV-Pro (desktop) version and not currently implemented in version 3.0 (Web Assembly).

### Fields
`<IDNr>        ` An index number for the Function. Sequential, beginning with zero

`<FunctionType>` The type of Function as determined by the application. Valid values are:
> 0 (Foreground)  
> 1 (Variable foreground)  
> 2 (Background)  

`<IDName>      ` The name of the Function as entered by the user.

`<Description> ` The description of the Function as entered by the user.

`<metadata>    ` Contains data entered by the user as Key/Value pairs. For example:  
>     <metadata>
>       <KeyName1>0</KeyName1>
>       <Another_Key_2 active="true" equation="3+1">4</Another_Key_2>
>     </metadata>  
> The first user entered Key is `KeyName1` and the Value is `0`.  
> The second user entered Key is `Another_Key_2` and the Value is `4`. The Value in this Key is calculated from an equation because the attribute `active="true"` is set, and the equation itself is contained in the attribute `equation="3+1"`.  
> ⚠️ Used by the FMV-Pro (desktop) version and not currently implemented in version 3.0 (Web Assembly).

### Attributes
`fnStyle  ` Indicates the model rendering style:  
> 0 (Traditional)  
> 1 (Modern)  
> 2 (Floating), and so on, as may be defined by the applications render options.

`x` and `y` These are the x,y coordinates for positioning the Function within the model space

`style    ` The selected pre-set colour of the Function:
> white, blue, green, grey, red, yellow, purple, custom  
> ℹ️ This attribute is not used from version 3.0 (Web Assembly) onwards. The color is stored as a value in the `color` attribute, and `style` is defaulted to 'custom' for backwards compatability.

`color    ` If the style is 'custom' then this is used to store the custom colour value.  
> ℹ️ The number is stored as a 32bit unsigned integer representing an RGB HEX color value.  
> For example, 0 = `#000000` ⚫ (black), 16777215 = `#FFFFFF` ⚪ (white) and 15007744 = `#FF0000` 🔴 (red).

`profileFn` The FMI Profile setting for the Output of an Entry Function:  
> 0 = Initial only (default)  
> An integer N = Initial and then every Nth Cycle  
> A number between 0 and 1, 0<p<1 = Random Probability p()

`profileI ` The FMI Profile setting for the Function's Inputs:  
> "All" or "Any". FRAM rules state that a Foreground Function must have at least one Input.

`profileP` `profileR` `profileC` `profileT` The FMI Profile settings for the remaining Aspects:
> "All", "Any" or "None". Blank is allowed and defaults to "All"

`orphans  ` Information about the presence of orphaned Aspects on the Function.  
> ℹ️ Used from version 3.0 (Web Assembly) onwards. Derived from base data and used to speed up calculations for graphics rendering. A string of 6 bits to indicate if an orphan is present on each of the six Aspects, in the order TCRPOI. For example, 0 means no orphans, 010100 means that orphans are present on Control and Precondition. Used to display the red rings on the Function rendering.

`isInput  ` "true" or "false" to indicate if the Function has at least one Input.  
> ℹ️ Used from version 3.0 (Web Assembly) onwards. Derived from base data and used to distinguish between Entry Functions and Exit Functions in graphics rendering and in FMI interpretations.

`Kt ` `Kp ` The calculated colour to display on the Function.  
> Used by both the Variability Tracer and the FMI interpretation that uses Metadata and equations.  
> ⚠️ Used by the FMV-Pro (desktop) version and not currently implemented in version 3.0 (Web Assembly).

`fnType   ` The variability type. Valid values are:  
> 0 (undefined)  
> 1 (Technological)  
> 2 (Human)  
> 3 (Organisational)  
> ⚠️ Not used in version 3.0 (Web Assembly).

`Tp       ` The potential output variability with respect to time:  
> 0 (Too early)  
> 1 (On time)  
> 2 (Too late)  
> 3 (Not at all)  
> ⚠️ Not used in version 3.0 (Web Assembly).

`Pp       ` The potential output variability with respect to precision:  
> 0 (Precise)  
> 1 (Acceptable)  
> 2 (Imprecise)  
> ⚠️ Not used in version 3.0 (Web Assembly).

## Controls, Inputs, Outputs, Preconditions, Resources, Times
These six sections (representing Aspects of a FRAM Function) use the same data structure so they will be explained together.  In the example below, `Control` can be replaced by `Input`, `Output`, `Precondition`, `Resource` or `Time`.
```
<FM>
  <Controls>
    <Control orphan="0">
      <IDNr>1</IDNr>
      <IDName>Lessons learned</IDName>
      <FunctionIDNr>2</FunctionIDNr>
    </Control>
  </Controls>
</FM>
```
### Settings
Controls, Inputs, Outputs, Preconditions, Resources and Times do not use attributes at the second level.

### Fields
`<IDNr>        ` A sequential index number.

`<IDName>      ` The name or label as entered by the user.  
> The IDName is used to generate potential couplings when an Output IDName matches the IDName of another aspect on another Function.

`<FunctionIDNr>` An index number that identifies the Function it belongs to by matching the Function's IDNr Field.  
> For example, an Output with the `FunctionIDNr` of `3` will be an output of the Function that has an `IDNr` of `3`.

### Attributes
`orphan` "true" or "false" to indicate if the aspect is an orphan. 
> An orphan means that the `IDName` does match any other aspect to make a potential coupling. More granular than the orphan attribute on the Function. Used to highlight the aspect name on the data entry sidebar.

## Aspects
The Aspects section was first used to store information specific to the display of a potential coupling (the line that connects two aspects from different Functions), such as the location of the label displaying the shared `IDName`. In later versions it also stores display settings and information on every coupling to speed up the graphical rendering and interaction of the model. Because this data is calculated and derived from the base data explained in the preceding chapters, it is not essential for a working data file and will be generated or overwritten by the FMV as needed.  
```
<FM>
  <Aspects scaleFunction="1" scaleAspect="1" scaleZoom="1">
    <Aspect x="0" y="0" directionX="from" directionY="to" outputFn="0" toFn="2" notGroup="true">
      <Name>0|Lessons learned|2|C</Name>
      <Curve>266.87|194.69|333.34|103.33|316.72|149.01|283.49|194.69|300.11|171.85</Curve>
      <Curve2>M 333.34 103.33 Q 316.72 149.01 300.11 171.85 Q 283.49 194.69 266.87 194.69</Curve2>
    </Aspect>
  </Aspects>
</FM>
```
### Settings
`scaleFunction` Saves the scale setting for the text size of the `IDName` displayed on all Functions.  
> Default is `1`.

`scaleAspect  ` Saves the scale setting for the text size of the `IDName` displayed on all aspect/coupling labels.  
> Default is `1`.

`scaleZoom    ` Saves the overall model scale zoom level.  
> The default for new models in the older FMV (desktop) versions is `1`. The default for new models in version 3.0 (Web Assembly) is `1.5`.

### Fields
`Name  ` A unique name for each coupling built from four data items separated by the pipe character `|`.  
> In the example above `0|Lessons learned|2|C`, the first data item is `0` that represents the `IDNr` of the Function that has the Output for the coupling.  
> The second data item, `Lessons learned`, is the shared `IDName` from the two aspects that create the coupling.  
> The third data item, in this example `2`, is the `IDNr` of the Function at the downstream end of the coupling.  
> The last data item, `C`, is the type of aspect that the coupling connects with on the downstream Function, where `C` = Control, `I` = Input, `P` = Precondition, `R` = Resource and `T` = Time.

`Curve ` Calculated coordinates used to draw the curve visualising the potential coupling.

`Curve2` The same `Curve` coordinates in a SVG Path format.  
> ℹ️ From version 3.0 (Web Assembly), the curve was calculated and stored as an SVG Path to speed up graphics rendering. This is represented by a "move to" coordinate followed by two smoothly joined quadratic Bezier curves with absolute coordinates. The previous `Curve` continues to be calculated and stored for backwards compatibility. 

### Attributes
`x` and `y` The x,y coordinates of the aspect/coupling label relative to the centre point of the curve.  
`directionX` and `directionY` Indicates the position direction of the label relative to the ends of the curve.  
> If `x` and `y` are both `0` then the label is exactly on the centre point of the curve (where the two Bezier curves join). Fractional numbers then represent a proportional distance to one or other end of the curve.  
> Valid values for `directionX` and `directionY` are "from" or "to", and indicates which end of the curve the label is closer to, where "from" is the downstream end and "to" is the Output end.  
> ℹ️ In the older FMV (desktop) versions the custom positioning of the label was unrestricted and sometimes led to the label disappearing out of bounds of the display if the Functions were moved. From version 3.0 (Web Assembly) onwards, the label is always snapped to a position somewhere along the curve. When the Functions are moved and the curve is redrawn, the label maintains its relative position along the new curve.

`outputFn` The `IDNr` of the Function that has the Output for the coupling.  
> The same as contained in the `Name` Field, stored here for faster reference during graphical rendering.

`toFn    ` The `IDNr` of the Function at the downstream end of the coupling.  
> The same as contained in the `Name` Field, stored here for faster reference during graphical rendering.

`notGroup` "true" or "false" to indicate if a coupling is internal to a group.  
> Used to turn off the display of a coupling if it is internal to a collapsed Group of Functions.

## Playbacks
In the older FMV (desktop) versions, the Playback functionality allowed for the manual recording and playback of an instantiation, to help visualise the activation of Functions and the realisation of potential couplings becoming actual couplings.

⚠️ From version 3.0 (Web Assembly) onwards, this has been superseded by the more automated visualisation of the FMI, the FRAM Model Interpreter, integrated into the FMV. (The two methods overlapped and were both present in the FMV-Pro desktop version).

The `Playbacks` section contains a list of Functions and Couplings to highlight in sequence during playback. The list was selected manually by the user. The format is not explained further because backwards compatibility will not be maintained. 

## Groups
Stores information needed to display and control the grouping of Functions on two levels, where a subset of Functions within a model may have a designated parent that the child Functions and their aspects can collapse into.

⚠️ Used by the FMV-Pro (desktop) version and not currently implemented in version 3.0 (Web Assembly).
```
<FM>
  <Groups>
    <Group active="false">
      <FunctionIDNr>4</FunctionIDNr>
      <CHILD>3|1|2</CHILD>
    </Group>
  </Groups>
</FM>
```
### Settings
Groups does not use attributes at the second level.

### Fields
`FunctionIDNr` The `IDNr` of the Function that acts as the parent.  
> When the Group is collapsed, this Function remains to represent the Group, displayed with a double line border. When collapsed, couplings from child Functions that connect with Functions outside the group will be displayed as connecting with the parent, and couplings internal to the Group will not be displayed.

`CHILD       ` A list of Function `IDNr`s that represent the children Functions of the Group.  
> The `IDNr` in the list are separated by the pipe character `|`.

### Attributes
`active` "true or "false" indicating the current status of the Group.  
> When the Group is collapsed the value is "true". When the Group is expanded the value is "false".

##Example file
```
```