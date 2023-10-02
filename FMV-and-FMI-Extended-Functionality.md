# Extended Functionality for the FRAM Model Visualiser and Interpreter (FMV/FMI)

## Getting Started

Before using the extended functionality, it is recommended that you use and understand the standard FMI functionality first, as explained in the [FRAM Model Visualiser Instructions](https://github.com/functionalresonance/FMV_Community_Edition/wiki/FRAM-Model-Visualiser-Instructions#fmi---fram-model-interpreter).

The extended functionality, that includes Metadata and Equations, allows for experimentation or simulation of different quantification methods. These features are currently included in a private repository that is an extension of the Community Edition, and available through a sponsorship tier.

* To access the Metadata extension you first need a GitHub account. If you have not done so already, use the Sign in / Sign up buttons in the top right of the GitHub site to create an account and login.
* If you are an existing FMV - Pro user with a paid license, then you can request access by sending an email to [Github@zerprize.com](mailto:Github@zerprize.com), stating your GitHub username.
* For other users, on the [FMV_Community_Edition](https://github.com/functionalresonance/FMV_Community_Edition) site, click the [❤️ **Sponsor**](https://github.com/sponsors/functionalresonance) button  
  * Under **Select a tier** click on Monthly  
  * Select the tier with the banner `Sponsors will be automatically invited to a private repository.`  
  * This will give you immediate access to the private repository.  
  * To run the application directly, sign in to the application using your GitHub account, at [fmv.zerprize.co.nz](https://fmv.zerprize.co.nz/) or [rpet.zerprize.co.nz](https://rpet.zerprize.co.nz/) and then send us an email at [Github@zerprize.com](mailto:Github@zerprize.com), and we will upgrade your FMV user.

The examples below use the [Leave Harbour example](https://github.com/functionalresonance/FRAM_Model_Examples/blob/main/Demonstrations/leave_harbour_example.xfmv) available for download along with other models from the GitHub repository [FRAM_Model_Examples](https://github.com/functionalresonance/FRAM_Model_Examples).

## Extended FMI Controls

When using the extended version of the FMV, the FMI Controls will display a different button in place of the FMI Log, `</>`, with the tooltip `Metadata`.  
![FMI Controls](https://github.com/functionalresonance/FMV_Community_Edition/blob/standard/Resources/metadata_1.png)  
Clicking this button will flip the FMI Controls to the top of the sidebar, above the Function controls, along with a new row of additional controls.
 - ![Cycle limit](https://github.com/functionalresonance/FMV_Community_Edition/blob/standard/Resources/metadata_cycle.png) **Cycle limit**: A number can be entered into this field to control automatic cycling of the FMI as follows:
   - **[Blank]**: This is the default behaviour of the FMI, where the `Continue Interpretation` control will progress through all Cycles until either all Exit functions have been activated, or no functions are activated in a Cycle.
   - **0**: The number zero is used to represent infinite cycles. When the interpretation is started using the `Continue Interpretation` control, then the default stop conditions are ignored and the interpretation will continue to Cycle until stopped manually by pressing the square stop button displayed on the `Continue Interpretation` control, or by pressing one of the other FMI Controls of `Reset FMI` or `Advance one cycle`.
   - **[Any other number]**: When a positive whole number is entered into the control, then the interpretation will continue for exactly that number of Cycles.
 - ![Move up](https://github.com/functionalresonance/FMV_Community_Edition/blob/standard/Resources/metadata_up.png)![Move down](https://github.com/functionalresonance/FMV_Community_Edition/blob/standard/Resources/metadata_down.png) **Move up / Move down**: When more than one Key-Value pair is defined in the Metadata for a given Function, then the Move up and Move down controls can be used to reorder the Metadata. This can become important if one Key-Value pair relies on the results of another Key-Value pair, as equations are calculated in order from top to bottom. Key-Value pairs are explained in more detail in a later section.
 - ![Link to external data](https://github.com/functionalresonance/FMV_Community_Edition/blob/standard/Resources/metadata_external.png) **Link to external data**: This control will open a file browser asking to upload a .csv data file, for use with the `lookup()` and `xref()` equation functions. This is explained in more detail in a later section. 
 - ![Show FMI LOG](https://github.com/functionalresonance/FMV_Community_Edition/blob/standard/Resources/metadata_log.png) **Show FMI LOG**: Display the 'FMI LOG' window containing text results of the interpretation, as available in the standard community edition of the FMV.
 - ![Display results setup](https://github.com/functionalresonance/FMV_Community_Edition/blob/standard/Resources/metadata_display.png) **Display results setup**: This functionality has not been developed and exists as a placeholder for future use, such as the coloured result bars displayed on Functions in the old FMV-Pro version.
 
## Creating Metadata
Metadata is always defined and displayed specific to individual Functions. To create new Metadata for a Function:
 - Activate the Metadata controls by clicking the `</>` Metadata button as described above, so that the FMI and Metadata controls are at the top of the sidebar.
 - Select a Function so that it is highlighted in the visualiser. New text boxes will appear below the Metadata controls, displaying the prompt text 'New_Key0'.  
   ![New Metadata Key](https://github.com/functionalresonance/FMV_Community_Edition/blob/standard/Resources/metadata_newkey.png)
 - Click in the new text box (it will turn yellow) and type in a new Key name. As shown by the prompt text, Key names must start with a capital letter and only contain letters, numbers, or an underscore `_`.

##