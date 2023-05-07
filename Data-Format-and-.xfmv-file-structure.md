## Overview
The FMV application is used to create and visualise FRAM models and stores all of the data in a text file with a ‘.xfmv’ file extension, using a standard XML format.

The data files can be viewed using a text editor or imported by any program that reads XML data.

The XML structure has four hierarchical levels:
1. The ‘root’ level sits within an `<FM>` tag.
2. The second level contains the following ten sections:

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
3. Each of the ten sections above can contain any number of tags that represent the elements of that section. For example, Functions in the FMV model are nested within the `<Functions>` tags, each having its own `<Function>` tag at the third level. 

   The next six sections are for the FMV model’s six Aspect types. Each `<Input>` tag is nested within the `<Inputs>` tag, and so on.

   (In the sample data file at the end of this document, there are two Functions shown within the `<Functions>` tag and two Inputs shown within the `<Inputs>` tag. The `<Outputs>` section only has one element, and so on.)

   `<Aspects>` is used to save general data about the display of the model on screen, and specific data about couplings, such as the location of a label that has been moved manually.

   `<Playbacks>` saves information for the Playback animation functionality.

   `<Groups>` saves information for the grouping functionality (currently used in the FMV-Pro desktop version).
4. The fourth level contains data specific to the elements within each section and is described in more detail in the following sections.

## Functions
To explain the XML structure and terminology used in the following sections, consider a single Function example from the sample data:  
```
<Functions>  
   <Function fnStyle="0" Tp="1" Pp="0" x="50" y="200" style="white" color="16777215" fnType="2">  
      <IDNr>0</IDNr>  
      <FunctionType>0</FunctionType>  
      <IDName>This is my Name</IDName>  
      <Description>This Function is designed to function</Description>  
   </Function>  
</Functions>
```


## Controls, Inputs, Outputs, Preconditions, Resources, Times
## Aspects
## Playbacks
## Groups

   


