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

   (In the sample data file at the end of this document, there are ten Functions shown within the `<Functions>` tag and six Inputs shown within the `<Inputs>` tag. The `<Controls>` section has two elements, and so on.)

   `<Aspects><Aspect>` is used to save general data about the display of the model on screen, and specific data about couplings, such as the location of a label that has been moved manually.

   `<Playbacks><Playback>` saves information for the Playback animation functionality.

   `<Groups><Group>` saves information for the grouping functionality (currently used in the FMV-Pro desktop version).
4. The **Fourth level** contains data specific to the elements within each third level including fields and attributes, described in more detail in the following chapters.

## Functions
To explain the XML structure and terminology used in the examples, consider a single Function example from the sample data:  
```
<FM>
  <Functions colour_t0="-1" colour_t1="0" colour_t2="0.5" colour_t3="1" colour_t4="2" c_t0_value="0x40cfff" c_t2_value="0xffff00" c_t4_value="0xf00000" colour_p0="-1" colour_p1="0" colour_p2="0.5" colour_p3="1" colour_p4="2" c_p0_value="0x40cfff" c_p2_value="0xffff00" c_p4_value="0xf00000" tracer_t="KeyName1" tracer_p="Another_Key_2">
    <Function x="14" y="160" style="white" color="16777215" fnStyle="0" profileFn="0" profileI="All" profileP="All" profileR="All" profileC="All" profileT="All" orphans="0" isInput="false" Kt="" Kp="" fnType="2" Tp="-1" Pp="-1">
      <IDNr>8</IDNr>  
       <FunctionType>2</FunctionType>  
      <IDName>Finish loading</IDName>  
      <Description>Entry Function that defines the starting boundary of the model.</Description>  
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
`IDNr        ` An index number for the Function. Sequential, beginning with zero

`FunctionType` The type of Function as determined by the application. Valid values are:
> 0 (Foreground)  
> 1 (Variable foreground)  
> 2 (Background)  

`IDName      ` The name of the Function as entered by the user.

`Description ` The description of the Function as entered by the user.

`metadata    ` Contains data entered by the user as Key/Value pairs. For example:  
>     <metadata>
>       <KeyName1>0</KeyName1>
>       <Another_Key_2 active="true" equation="3+1">4</Another_Key_2>
>     </metadata>  
> The first user entered Key is `KeyName1` and the Value is `0`.  
> The second user entered Key is `Another_Key_2` and the Value is `4`. The Value in this Key is calculated from an equation because the attribute `active="true"` is set, and the equation itself is contained in the attribute `equation="3+1"`.  
> ⚠️ Used by the FMV-Pro (desktop) version and not currently implemented in version 3.0 (Web Assembly).

### Attributes
`x` and `y` These are the x,y coordinates for positioning the Function within the model space

`style    ` The selected pre-set colour of the Function:
> white, blue, green, grey, red, yellow, purple, custom  
> ℹ️ This attribute is not used from version 3.0 (Web Assembly) onwards. The color is stored as a value in the `color` attribute, and `style` is defaulted to 'custom' for backwards compatability.

`color    ` If the style is 'custom' then this is used to store the custom colour value.  
> ℹ️ The number is stored as a 32bit unsigned integer representing an RGB HEX color value.  
> For example, 0 = `#000000` ⚫ (black), 16777215 = `#FFFFFF` ⚪ (white) and 15007744 = `#FF0000` 🔴 (red).

`fnStyle  ` Indicates the model rendering style:  
> 0 (Traditional)  
> 1 (Modern)  
> 2 (Floating), and so on, as may be defined by the applications render options.

`profileFn` The FMI Profile setting for the Output of an Entry Function:  
> 0 = Initial only (default)  
> An integer N = Initial and then every Nth Cycle  
> A number between 0 and 1, 0<p<1 = Random Probability p()

`profileI ` The FMI Profile setting for the Function's Inputs:  
> "All" or "Any". FRAM rules state that a Foreground Function must have at least one Input.

`profileP` `profileR` `profileC` `profileT` The FMI Profile settings for the remaining Aspects:
> "All", "Any" or "None". Blank is allowed and defaults to "All"

`orphans  ` Information about the presence of orphaned Aspects on the Function.  
> ℹ️ Used from version 3.0 (Web Assembly) onwards. Derived from base data and used to speed up calculations for graphics rendering. A decimal integer representing a string of 6 bits to indicate if an orphan is present on each of the six Aspects, in the order TCRPOI. For example, 0 means no orphans, and 20 would translate to 010100 (binary 20) meaning that orphans are present on Control and Precondition. Used to display the red rings on the Function rendering.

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
    <Control orphan="false">
      <IDNr>1</IDNr>
      <IDName>Ship's Standing Orders</IDName>
      <FunctionIDNr>9</FunctionIDNr>
      <Description>null</Description>
    </Control>
  </Controls>
</FM>
```
### Settings
Controls, Inputs, Outputs, Preconditions, Resources and Times do not use attributes at the second level.

### Fields
`IDNr        ` A sequential index number.

`IDName      ` The name or label as entered by the user.  
> The IDName is used to generate potential couplings when an Output IDName matches the IDName of another aspect on another Function.

`FunctionIDNr` An index number that identifies the Function it belongs to by matching the Function's IDNr Field.  
> For example, an Output with the `FunctionIDNr` of `9` will be an output of the Function that has an `IDNr` of `9`.

`Description   ` Included in the original file format but not used by the FMV. Defaults to `null`.

### Attributes
`orphan` "true" or "false" to indicate if the aspect is an orphan.  
> An orphan means that the `IDName` does match any other aspect to make a potential coupling. More granular than the orphan attribute on the Function. Used to highlight the aspect name on the data entry sidebar.

## Aspects
The Aspects section was first used to store information specific to the display of a potential coupling (the line that connects two aspects from different Functions), such as the location of the label displaying the shared `IDName`. In later versions it also stores display settings and information on every coupling to speed up the graphical rendering and interaction of the model. Because this data is calculated and derived from the base data explained in the preceding chapters, it is not essential for a working data file and will be generated or overwritten by the FMV as needed.  
```
<FM>
  <Aspects scaleFunction="1" scaleAspect="1" scaleZoom="1.5">
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="0" toFn="5">
      <Name>0|Vessel has left harbour|5|I</Name>
      <Curve>592.5|173|542|280.45|522|226.73|612.5|226.73|567.25|226.73</Curve>
      <Curve2>M 542 280.45 Q 522 226.73 567.25 226.73 Q 612.5 226.73 592.5 173</Curve2>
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
> In the example above `0|Vessel has left harbour|5|I`, the first data item is `0` that represents the `IDNr` of the Function that has the Output for the coupling.  
> The second data item, `Vessel has left harbour`, is the shared `IDName` from the two aspects that create the coupling.  
> The third data item, in this example `5`, is the `IDNr` of the Function at the downstream end of the coupling.  
> The last data item, `I`, is the type of aspect that the coupling connects with on the downstream Function, where `C` = Control, `I` = Input, `P` = Precondition, `R` = Resource and `T` = Time.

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

The `Playbacks` section contains a list of Functions and Couplings to highlight in sequence during playback. The list was selected manually by the user.  
```
<FM>
  <Playbacks>
    <Playback type="0">8</Playback>
    <Playback type="1" from="8" to="7" Nr="I">8|Clear to call for harbour stations|7|I</Playback>
    <Playback type="0">7</Playback>
    <Playback type="2">END</Playback>
  </Playbacks>
</FM>
```
The format is not explained further because backwards compatibility will not be maintained. 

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

## Example file
```
<?xml version="1.0" standalone="yes"?>
<FM Version="0,0,9,0">
  <Functions colour_t0="-1" colour_t1="0" colour_t2="0.5" colour_t3="1" colour_t4="2" c_t0_value="0x40cfff" c_t2_value="0xffff00" c_t4_value="0xf00000" colour_p0="-1" colour_p1="0" colour_p2="0.5" colour_p3="1" colour_p4="2" c_p0_value="0x40cfff" c_p2_value="0xffff00" c_p4_value="0xf00000" tracer_t="KeyName1" tracer_p="Another_Key_2">
    <Function x="499" y="123" fnStyle="0" fnType="2" Kt="" Kp="" profileFn="0" profileI="All" profileP="All" profileR="All" profileC="All" profileT="All" style="custom" color="0" orphans="0" isInput="true">
      <IDNr>0</IDNr>
      <IDName>Leave harbour</IDName>
      <FunctionType>0</FunctionType>
      <Description>null</Description>
      <Variable>test1</Variable>
      <metadata>
        <KeyName1 active="true" equation="I7_KeyName1"></KeyName1>
        <Another_Key_2 active="true" equation="I7_Another_Key_2"></Another_Key_2>
      </metadata>
    </Function>
    <Function x="337.9" y="316.9" fnType="2" Tp="-1" Pp="-1" Kt="" Kp="" fnStyle="0" style="custom" profileFn="0" profileI="All" profileP="All" profileR="All" profileC="All" profileT="All" color="16711680" orphans="0" isInput="true">
      <IDNr>1</IDNr>
      <IDName>Close bow doors</IDName>
      <FunctionType>0</FunctionType>
      <Description>null</Description>
    </Function>
    <Function x="302" y="9" fnType="1" Tp="-1" Pp="-1" Kt="" Kp="" fnStyle="0" profileFn="0" profileI="All" profileP="All" profileR="All" profileC="All" profileT="All" style="blue" color="108251" orphans="0" isInput="true">
      <IDNr>2</IDNr>
      <IDName>Drop moorings</IDName>
      <FunctionType>0</FunctionType>
      <Description>null</Description>
    </Function>
    <Function x="291.2500305175781" y="163.00003051757813" fnType="3" Tp="-1" Pp="-1" Kt="" Kp="" fnStyle="0" profileFn="0" profileI="All" profileP="All" profileR="All" profileC="All" profileT="All" orphans="0" isInput="false">
      <IDNr>3</IDNr>
      <IDName>SSO</IDName>
      <FunctionType>2</FunctionType>
      <Description>null</Description>
    </Function>
    <Function x="146.5" y="366" fnType="2" Tp="-1" Pp="-1" Kt="" Kp="" fnStyle="0" profileFn="0" profileI="All" profileP="All" profileR="All" profileC="All" profileT="All" orphans="0" isInput="false">
      <IDNr>4</IDNr>
      <IDName>Supervising crew</IDName>
      <FunctionType>2</FunctionType>
      <Description>null</Description>
    </Function>
    <Function x="536" y="230.45" fnType="1" style="white" color="16777215" Tp="-1" Pp="-1" Kt="" Kp="" Kdt="0" fnStyle="0" profileFn="0" profileI="All" profileP="All" profileR="All" profileC="All" profileT="All" orphans="0" isInput="true">
      <IDNr>5</IDNr>
      <IDName>Commence voyage</IDName>
      <FunctionType>2</FunctionType>
      <Description>null</Description>
    </Function>
    <Function x="469.45" y="18.65" fnType="3" Kt="" Kp="" fnStyle="0" profileFn="0" profileI="All" profileP="All" profileR="All" profileC="All" profileT="All" orphans="0" isInput="false">
      <IDNr>6</IDNr>
      <IDName>Sailing Schedule</IDName>
      <FunctionType>2</FunctionType>
      <Description>null</Description>
    </Function>
    <Function x="134.85" y="93.75" fnType="2" fnStyle="0" Tp="-1" Pp="-1" Kt="" Kp="" style="white" color="16777215" profileFn="0" profileI="All" profileP="All" profileR="All" profileC="All" profileT="All" orphans="0" isInput="true">
      <IDNr>7</IDNr>
      <IDName>Man harbour stations</IDName>
      <FunctionType>0</FunctionType>
      <Description>null</Description>
      <metadata>
        <KeyName1>1</KeyName1>
        <Another_Key_2>-1</Another_Key_2>
      </metadata>
    </Function>
    <Function x="14" y="160" style="white" color="16777215" fnStyle="0" profileFn="0" profileI="All" profileP="All" profileR="All" profileC="All" profileT="All" orphans="0" isInput="false" Kt="" Kp="" fnType="2" Tp="-1" Pp="-1">
      <IDNr>8</IDNr>
      <FunctionType>2</FunctionType>
      <IDName>Finish loading</IDName>
      <Description>Entry Function that defines the starting boundary of the model.</Description>
      <metadata>
        <KeyName1>0</KeyName1>
        <Another_Key_2 active="true" equation="3+1">4</Another_Key_2>
      </metadata>
    </Function>
    <Function x="53.8" y="288.75" fnType="1" fnStyle="0" Tp="2" Pp="-1" Kt="" Kp="" style="custom" color="6266847" profileFn="0" profileI="All" profileP="All" profileR="All" profileC="All" profileT="All" orphans="0" isInput="true">
      <IDNr>9</IDNr>
      <IDName>Trim vessel</IDName>
      <FunctionType>1</FunctionType>
      <Description>null</Description>
      <metadata>
        <KeyName1 active="true"></KeyName1>
      </metadata>
    </Function>
  </Functions>
  <Controls>
    <Control orphan="false">
      <IDNr>0</IDNr>
      <IDName>Ship's Standing Orders</IDName>
      <FunctionIDNr>1</FunctionIDNr>
      <Description>null</Description>
    </Control>
    <Control orphan="false">
      <IDNr>1</IDNr>
      <IDName>Ship's Standing Orders</IDName>
      <FunctionIDNr>9</FunctionIDNr>
      <Description>null</Description>
    </Control>
  </Controls>
  <Inputs>
    <Input orphan="false">
      <IDNr>0</IDNr>
      <IDName>Harbour stations are manned</IDName>
      <FunctionIDNr>0</FunctionIDNr>
      <Description>null</Description>
    </Input>
    <Input orphan="false">
      <IDNr>1</IDNr>
      <IDName>Assistant bosun at bow doors</IDName>
      <FunctionIDNr>1</FunctionIDNr>
      <Description>null</Description>
    </Input>
    <Input orphan="false">
      <IDNr>2</IDNr>
      <IDName>Harbour stations are manned</IDName>
      <FunctionIDNr>2</FunctionIDNr>
      <Description>null</Description>
    </Input>
    <Input orphan="false">
      <IDNr>3</IDNr>
      <IDName>Vessel has left harbour</IDName>
      <FunctionIDNr>5</FunctionIDNr>
      <Description>null</Description>
    </Input>
    <Input orphan="false">
      <IDNr>4</IDNr>
      <IDName>Clear to call for harbour stations</IDName>
      <FunctionIDNr>7</FunctionIDNr>
    </Input>
    <Input orphan="false">
      <IDNr>5</IDNr>
      <IDName>Loading is completed</IDName>
      <FunctionIDNr>9</FunctionIDNr>
      <Description>null</Description>
    </Input>
  </Inputs>
  <Outputs>
    <Output orphan="false">
      <IDNr>0</IDNr>
      <IDName>Vessel has left harbour</IDName>
      <FunctionIDNr>0</FunctionIDNr>
      <Description>null</Description>
    </Output>
    <Output orphan="false">
      <IDNr>1</IDNr>
      <IDName>Bow doors are closed</IDName>
      <FunctionIDNr>1</FunctionIDNr>
      <Description>null</Description>
    </Output>
    <Output orphan="false">
      <IDNr>2</IDNr>
      <IDName>Moorings have been dropped</IDName>
      <FunctionIDNr>2</FunctionIDNr>
      <Description>null</Description>
    </Output>
    <Output orphan="false">
      <IDNr>3</IDNr>
      <IDName>Sailing schedule</IDName>
      <FunctionIDNr>6</FunctionIDNr>
      <Description>null</Description>
    </Output>
    <Output orphan="false">
      <IDNr>4</IDNr>
      <IDName>Ship's Standing Orders</IDName>
      <FunctionIDNr>3</FunctionIDNr>
      <Description>null</Description>
    </Output>
    <Output orphan="false">
      <IDNr>5</IDNr>
      <IDName>Loading Officer</IDName>
      <FunctionIDNr>4</FunctionIDNr>
      <Description>null</Description>
    </Output>
    <Output orphan="false">
      <IDNr>6</IDNr>
      <IDName>Harbour stations are manned</IDName>
      <FunctionIDNr>7</FunctionIDNr>
      <Description>null</Description>
    </Output>
    <Output orphan="false">
      <IDNr>7</IDNr>
      <IDName>Assistant bosun at bow doors</IDName>
      <FunctionIDNr>7</FunctionIDNr>
      <Description>null</Description>
    </Output>
    <Output orphan="false">
      <IDNr>8</IDNr>
      <IDName>Chain in place</IDName>
      <FunctionIDNr>8</FunctionIDNr>
      <Description>null</Description>
    </Output>
    <Output orphan="false">
      <IDNr>9</IDNr>
      <IDName>Loading is completed</IDName>
      <FunctionIDNr>8</FunctionIDNr>
      <Description>null</Description>
    </Output>
    <Output orphan="false">
      <IDNr>10</IDNr>
      <IDName>Clear to call for harbour stations</IDName>
      <FunctionIDNr>8</FunctionIDNr>
      <Description>null</Description>
    </Output>
    <Output orphan="false">
      <IDNr>11</IDNr>
      <IDName>Vessel is trimmed</IDName>
      <FunctionIDNr>9</FunctionIDNr>
      <Description>null</Description>
    </Output>
  </Outputs>
  <Preconditions>
    <Precondition orphan="false">
      <IDNr>0</IDNr>
      <IDName>Vessel is trimmed</IDName>
      <FunctionIDNr>0</FunctionIDNr>
      <Description>null</Description>
    </Precondition>
    <Precondition orphan="false">
      <IDNr>1</IDNr>
      <IDName>Bow doors are closed</IDName>
      <FunctionIDNr>0</FunctionIDNr>
      <Description>null</Description>
    </Precondition>
    <Precondition orphan="false">
      <IDNr>2</IDNr>
      <IDName>Moorings have been dropped</IDName>
      <FunctionIDNr>0</FunctionIDNr>
      <Description>null</Description>
    </Precondition>
    <Precondition orphan="false">
      <IDNr>3</IDNr>
      <IDName>Chain in place</IDName>
      <FunctionIDNr>1</FunctionIDNr>
      <Description>null</Description>
    </Precondition>
    <Precondition orphan="false">
      <IDNr>4</IDNr>
      <IDName>Harbour stations are manned</IDName>
      <FunctionIDNr>1</FunctionIDNr>
      <Description>null</Description>
    </Precondition>
  </Preconditions>
  <Resources>
    <Resource orphan="false">
      <IDNr>0</IDNr>
      <IDName>Loading Officer</IDName>
      <FunctionIDNr>1</FunctionIDNr>
      <Description>null</Description>
    </Resource>
  </Resources>
  <Times>
    <Time orphan="false">
      <IDNr>0</IDNr>
      <IDName>Sailing schedule</IDName>
      <FunctionIDNr>0</FunctionIDNr>
      <Description>null</Description>
    </Time>
  </Times>
  <Playbacks>
    <Playback type="0">8</Playback>
    <Playback type="1" from="8" to="7" Nr="I">8|Clear to call for harbour stations|7|I</Playback>
    <Playback type="0">7</Playback>
    <Playback type="2">END</Playback>
  </Playbacks>
  <Aspects Enhanced="true" scaleFunction="1" scaleAspect="1" scaleZoom="1.5" WebEnhanced="notupdated">
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="0" toFn="5">
      <Name>0|Vessel has left harbour|5|I</Name>
      <Curve>592.5|173|542|280.45|522|226.73|612.5|226.73|567.25|226.73</Curve>
      <Curve2>M 542 280.45 Q 522 226.73 567.25 226.73 Q 612.5 226.73 592.5 173</Curve2>
    </Aspect>
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="1" toFn="0">
      <Name>1|Bow doors are closed|0|P</Name>
      <Curve>431.4|366.9|527|211|503.1|288.95|455.3|366.9|479.2|327.93</Curve>
      <Curve2>M 527 211 Q 503.1 288.95 479.2 327.93 Q 455.3 366.9 431.4 366.9</Curve2>
    </Aspect>
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="2" toFn="0">
      <Name>2|Moorings have been dropped|0|P</Name>
      <Curve>395.5|59|527|211|461.25|211|428.38|59|444.81|135</Curve>
      <Curve2>M 527 211 Q 461.25 211 444.81 135 Q 428.38 59 395.5 59</Curve2>
    </Aspect>
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="3" toFn="1">
      <Name>3|Ship's Standing Orders|1|C</Name>
      <Curve>384.75|213|409.4|328.9|409.4|270.95|397.08|213|403.24|241.98</Curve>
      <Curve2>M 409.4 328.9 Q 409.4 270.95 403.24 241.98 Q 397.08 213 384.75 213</Curve2>
    </Aspect>
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="3" toFn="9">
      <Name>3|Ship's Standing Orders|9|C</Name>
      <Curve>384.75|213|125.3|300.75|275.03|300.75|404.75|256.88|339.89|278.81</Curve>
      <Curve2>M 125.3 300.75 Q 275.03 300.75 339.89 278.81 Q 404.75 256.88 384.75 213</Curve2>
    </Aspect>
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="4" toFn="1">
      <Name>4|Loading Officer|1|R</Name>
      <Curve>240|416|409.4|404.9|409.4|424.9|260|424.9|367.05|424.9</Curve>
      <Curve2>M 409.4 404.9 Q 409.4 424.9 367.05 424.9 Q 260 424.9 240 416</Curve2>
    </Aspect>
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="6" toFn="0">
      <Name>6|Sailing schedule|0|T</Name>
      <Curve>562.95|68.65|527|135|507|118.41|582.95|118.41|544.98|118.41</Curve>
      <Curve2>M 527 135 Q 507 118.41 544.98 118.41 Q 582.95 118.41 562.95 68.65</Curve2>
    </Aspect>
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="7" toFn="0">
      <Name>7|Harbour stations are manned|0|I</Name>
      <Curve>228.35|143.75|505|173|435.84|173|297.51|143.75|366.68|158.38</Curve>
      <Curve2>M 505 173 Q 435.84 173 366.68 158.38 Q 297.51 143.75 228.35 143.75</Curve2>
    </Aspect>
    <Aspect x="0.329" y="0.694" directionX="to" directionY="from" notGroup="true" outputFn="7" toFn="1">
      <Name>7|Harbour stations are manned|1|P</Name>
      <Curve>228.35|143.75|365.9|404.9|297.13|404.9|262.74|143.75|279.93|274.33</Curve>
      <Curve2>M 365.9 404.9 Q 297.13 404.9 279.93 274.33 Q 262.74 143.75 228.35 143.75</Curve2>
    </Aspect>
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="7" toFn="2">
      <Name>7|Harbour stations are manned|2|I</Name>
      <Curve>228.35|143.75|308|59|288.09|59|248.26|143.75|268.18|101.38</Curve>
      <Curve2>M 308 59 Q 288.09 59 268.18 101.38 Q 248.26 143.75 228.35 143.75</Curve2>
    </Aspect>
    <Aspect x="0.642" y="0.748" directionX="from" directionY="from" notGroup="true" outputFn="7" toFn="1">
      <Name>7|Assistant bosun at bow doors|1|I</Name>
      <Curve>228.35|143.75|343.9|366.9|315.01|366.9|257.24|143.75|286.13|255.33</Curve>
      <Curve2>M 343.9 366.9 Q 315.01 366.9 286.13 255.33 Q 257.24 143.75 228.35 143.75</Curve2>
    </Aspect>
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="8" toFn="1">
      <Name>8|Chain in place|1|P</Name>
      <Curve>107.5|210|365.9|404.9|236.7|404.9|172.1|210|204.4|307.45</Curve>
      <Curve2>M 365.9 404.9 Q 236.7 404.9 204.4 307.45 Q 172.1 210 107.5 210</Curve2>
    </Aspect>
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="8" toFn="9">
      <Name>8|Loading is completed|9|I</Name>
      <Curve>107.5|210|59.8|338.75|39.8|290.47|127.5|258.28|83.65|274.38</Curve>
      <Curve2>M 59.8 338.75 Q 39.8 290.47 83.65 274.38 Q 127.5 258.28 107.5 210</Curve2>
    </Aspect>
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="8" toFn="7">
      <Name>8|Clear to call for harbour stations|7|I</Name>
      <Curve>107.5|210|140.85|143.75|132.51|143.75|115.84|210|124.18|176.88</Curve>
      <Curve2>M 140.85 143.75 Q 132.51 143.75 124.18 176.88 Q 115.84 210 107.5 210</Curve2>
    </Aspect>
    <Aspect x="0" y="0" directionX="from" directionY="to" notGroup="true" outputFn="9" toFn="0">
      <Name>9|Vessel is trimmed|0|P</Name>
      <Curve>147.3|338.75|527|211|432.08|274.88|242.23|338.75|337.15|306.81</Curve>
      <Curve2>M 527 211 Q 432.08 274.88 337.15 306.81 Q 242.23 338.75 147.3 338.75</Curve2>
    </Aspect>
  </Aspects>
  <Groups>
    <Group active="false">
      <FunctionIDNr>7</FunctionIDNr>
      <CHILD>8|9</CHILD>
    </Group>
    <Group active="false">
      <FunctionIDNr>4</FunctionIDNr>
      <CHILD>3|1|2</CHILD>
    </Group>
  </Groups>
</FM>
```