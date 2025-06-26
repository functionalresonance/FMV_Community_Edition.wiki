The old FMV Pro is now called the FMV Analysis Sandbox.
This is a fork from the FMV Community Edition that has the Metadata and Equations added to extend the FMI functionality.

If you want to use or experiment with the Metadata, make sure you have a GitHub account, check out the Sponsor levels and send an email to us at GitHub@zerprize.com.

We need to add a proper manual here for using the Metadata, but I will make some notes to get started.

The first thing you should do is be familiar with the Community Edition functionality, especially the section on the FMI - FRAM Model Interpreter: 
[FRAM Model Visualiser Instructions](https://github.com/Zerprize-Limited/FMV_Community_Edition/wiki/FRAM-Model-Visualiser-Instructions)

Before you can use Metadata, your model needs to function correctly with the FMI.

Next, there is a published article here that give some examples of how to used specific Metadata functionality: 
[Using a Metadata Approach to Extend the Functional Resonance Analysis Method to Model Quantitatively, Emergent Behaviours in Complex Systems](https://www.mdpi.com/2710938)

Here are some notes on the special Metadata Keys that can be added to further extend the functionality of the FMI. Note that their values can be static or derived from an equation:

**Variable:** 1 or true will draw the sine wave variability symbol on the Function.

**Activate:** If this is not present an activated Function will always produce its Outputs. If this is present, the Function will only produce its Outputs if this has a value of 1 or true. If the value contains the name of an Output, then only that Output will be produced. It can name more than one Output if their names are listed with a separator.

**Hold:** If this is not present an activated Function will consume all Aspects when it produces an Output. If this is present, the Function will not consume any Aspects if this has a value of 1 or true. If the value contains the name of an Aspect, then that Aspect specifically will not be consumed. More than one Aspect can be named in a delimited list.

**Consume:** If this is not present an activated Function will only consume Inputs and other Aspects if it produces an Output. If this is present and the value is 1 or true, then the Function will consume all Inputs when an Output is not produced. Inputs can be consumed selectively by listing their names in the value.



