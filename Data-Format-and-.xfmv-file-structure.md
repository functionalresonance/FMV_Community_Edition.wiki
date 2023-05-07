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
   <Functions>  
      <Function fnStyle="0" Tp="1" Pp="0" x="50" y="200" style="white" color="16777215" fnType="2">  
         <IDNr>0</IDNr>  
         <FunctionType>0</FunctionType>  
         <IDName>This is my Name</IDName>  
         <Description>This Function is designed to function</Description>  
      </Function>  
   </Functions>
</FM>
```
The third level `Function` is contained within a second level `Functions` section. The first and second levels will not be shown or explained further in any following examples, they should be assumed.

The `Function` has four data fields at the Fourth level, `IDNr`, `FunctionType`, `IDName` and `Description`. The data for these fields is contained between the opening and closing tags of the field, for example, the data for `<IDNr>0</IDNr>` is `0`.

The `Function` has eight attributes that are contained within the `Function` opening tag, such as `fnStyle` and `color`. In general, attributes describe properties and data is more results orientated. Explanations for the fields and attributes follows.

### Fields
`<IDNr>        ` An index number for the Function. Sequential, beginning with zero  
`<FunctionType>` The type of Function as determined by the application. Valid values are:  
`                  ` 0 (Foreground), 1 (Variable foreground) , 2 (Background)  
`<IDName>      ` The name of the Function as entered  
`<Description> ` The description of the Function as entered

### Attributes
`fnStyle  ` Indicates the model rendering style:  
`             ` 0 (Traditional), 1 (Modern), 2 (Floating), and so on, as may be defined by the applications render options.  
`style    ` The selected pre-set colour of the Funciton:  
white, blue, green, grey, red, yellow, purple, custom  
`color    ` If the style is ‘custom’ then this is used to store the custom colour value.  
`fnType   ` The variability type. Valid values are:  
`             ` 0 (undefined)  
`             ` 1 (Technological)  
`             ` 2 (Human)  
`             ` 3 (Organisational)  
`x` and `y` These are the x,y coordinates for positioning the Function within the model space  
`Tp       ` The potential output variability with respect to time:  
`             ` 0 (Too early)  
`             ` 1 (On time)  
`             ` 2 (Too late)  
`             ` 3 (Not at all)  
`Pp       ` The potential output variability with respect to precision:  
`             ` 0 (Precise)  
`             ` 1 (Acceptable)  
`             ` 2 (Imprecise)  

## Controls, Inputs, Outputs, Preconditions, Resources, Times
## Aspects
## Playbacks
## Groups

   


