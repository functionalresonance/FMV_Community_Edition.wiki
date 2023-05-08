# Instructions for use of the FRAM Model Visualiser (FMV)
## Installation
The FMV is used to model complex socio-technical systems using the Functional Resonance Analysis Method - FRAM.
The software is a Web Assembly application that runs in a users web browser and is available at: 
[fmv.zerprize.co.nz](https://fmv.zerprize.co.nz). Testing has been completed in Edge and Chrome, but proper functionality is expected in any modern browser. The application can be installed to run in its own window and offline by following your browser's instructions for installing a Progressive Web Application, or PWA.

When you first open the application as an anonymous user, a basic user interface is presented with the functionality suitable for learning and building FRAM models, or for simply viewing and presenting models created by others. In the top right of the menu bar, a login option ![login](https://github.com/Zerprize-Limited/FMV_Community_Edition/blob/master/Resources/Login.png) allows for free user registration and unlocks additional features, all of which are explained in this manual. If you have used the application previously and are trying to update to a later version, you may have to perform a Hard Reset, in Edge this is Ctrl+Shift+R but check with your specific browser.

The program is free software provided under the following license. The source code, this manual and other resources are available on GitHub: [github.com/Zerprize-Limited/FMV_Community_Edition](https://github.com/Zerprize-Limited/FMV_Community_Edition) 

    FMV - FRAM Model Visualiser
    Copyright © 2021 ZERPRIZE LIMITED

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU Affero General Public License as published
    by the Free Software Foundation, either version 3 of the License, or
    any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU Affero General Public License for more details.

    You should have received a copy of the GNU Affero General Public License
    along with this program.  If not, see <https://www.gnu.org/licenses/>.

## Using the FMV
### Project Control
The menu bar along the top has the following items, explained from left to right:  
![Menu bar](https://github.com/Zerprize-Limited/FMV_Community_Edition/blob/master/Resources/Menubar.png)  
- **Open (upload)**: Opens a file browser for selecting a project data file saved previously or supplied, and loads it into the visualiser. Any `.xfmv` file saved from any version of FMV is compatible. To create a new file from a blank screen, if a previous file has already been loaded, simply refresh the browser window (In Edge this is Ctrl+R or in many browsers F5).
- **Save (download)**: Saves the current project by downloading a data file to the default downloads folder. This behaviour is the same as a website and is the most universal to work in any browser on any operating system, as the application does not have direct access to a users file structure. The user is then responsible for naming the files and organising them in their preferred location.
- **Save image**: Saves the visualisation of the current project as an SVG file (Scalable Vector Graphic). The file is saved in the downloads folder with the same name as the project, but a `.svg` file extension. The image is exactly what currently appears in the visualiser, for example it will include highlighting if a Function is selected. The SVG format can be viewed in a web browser, inserted into documents and edited in many graphics applications. The initial size will match the current zoom level of the visualiser but it can be scaled without any loss of resolution, and as such, is a suitable or preferred format for both electronic and print publication.  
- **Zoom Out**: Zooms out, making the model smaller in the visualiser window.  
- **Zoom to fill**: Adjusts the zoom level so that the current model fits within the visible window and can be view in its entirety without scrolling.  
- **Zoom In**: Zooms in, making the model larger in the visualiser window.  
  ℹ️ In addition to the zoom level of the visualiser window, it is also possible to adjust the overall zoom level of the browser window. This can be accessed from the browser menu, or on most systems by holding the Ctrl key and using the mouse scroll wheel. This will change the view of the entire application including the menu buttons and controls. A combination of these options should be used to setup the preferred environment.  
- **Undo**: Will undo changes made to a model, such as changing text, moving Functions or changing zoom levels. Will undo one change at a time stepping backwards.  
- **Redo**: If Undo has been used, this will reverse the undo steps one at a time, restoring the changes.  
- **Show Aspect labels**: Aspect labels are shown on the potential couplings, the connecting lines in the visualiser window. This will turn them off so they are no longer displayed, and when used again will turn them back on, cycling between the two states. This can be used to remove clutter when focusing on the Functions and the potential couplings.  
- **Model rendering**: Cycles through the available rendering options for how the Function hexagons are drawn in the visualiser window. The default is 'Traditional', representing how Functions were portrayed in the original FRAM publications. The next two options have been available in previous versions and are referred to as 'Modern' and 'Floating', inspired by custom graphics from research publications. Three additional renders have been added to showcase the flexibility of the render options setup file now available in the public source code. 'Autonomy' was inspired by the [Assuring Autonomy International Programme](https://www.york.ac.uk/assuring-autonomy/training/films/) at the University of York.  
- **Table view**: Provides access to the data generated by the model creation in a table format. Different sections of data can be turned on and off, and then saved as CSV files for use in other application or for further analysis. The control cycles through three views; a split-screen between the table view and the visualiser window, full-screen table view, and back to the full-screen visualiser window. Functions highlighted in the visualiser will also be highlighted in the table. The table columns can be sorted and some of them can be filtered. The split-screen can be extended across two screens to appear as both full-screen table and full-screen visualiser at the same time. To work with FRAM models more extensively using spreadsheets, refer to [myFRAM](https://sites.google.com/uniroma1.it/resilienceperspectives/myfram) from the Industrial Systems Engineering group at Sapienza University of Rome.  
- **Reload**: If the browser has been refreshed, or closed and reopened, and work has been lost, this will attempt to reload the last model that was being worked on. Even when the computer is shut down and restarted, this should reload the most current work.  
- **Login/Logout**: When the application is first opened as an anonymous user, this is displayed as a login icon, used to log in to the application to unlock the full range of functionality. When logged in, it is displayed as a logout icon, used to log off and return to the basic view.  
- **Info**: Displays a basic instructions screen and provides access to additional content including this manual, the license and the source code.


 