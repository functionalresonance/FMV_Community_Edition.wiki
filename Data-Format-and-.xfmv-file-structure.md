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
>        <KeyName1>0</KeyName1>
>        <Another_Key_2 active="true" equation="3+1">4</Another_Key_2>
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
> ⚠️ This attribute is not used from version 3.0 (Web Assembly) onwards. The color is stored as a value in the `color` attribute, and `style` is defaulted to 'custom' for backwards compatability.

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
## Aspects
## Playbacks
## Groups

   


