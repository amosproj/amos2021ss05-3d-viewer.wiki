
**Acronyms and/or Abbreviations**









This document provides technical information about the 3D Panorama viewer architecture overview.
The Architecture overview describes the various components and interfaces within the Software and how they are linked to each other. Below is the Back and Front-end development architecture component of the 3D Panorama viewer Software.



**1. Runtime Components**


![](https://user-images.githubusercontent.com/73950780/119861956-41439300-bf18-11eb-9891-2ef3365abf21.jpg)



The runtime components of this project has JavaScript as the programming language. Visual Studio Code which is a free-ware source code editor made by Microsoft for Windows was used(Can use any Code editor). The Visual Studio code, linked with Three.js, a cross-browser JavaScript library and application programming interface, which is used to create and display animated 3D computer graphics in a web browser using WebGL, acts as the framework. The source code is hosted in a repository on GitHub. WebGL is the API that allows the images to be displayed.

Cascading Style Sheets (CSS) is used to layout and Structure HTML web pages. Lastly, to be able to view the 3D panorama, a Live Server, which is a Plug-in that is installed on the Visual Studio(Code editor used for this project), is used to visualize the various functions of the Software on a selected Browser.




**2. Code Components**


![](https://user-images.githubusercontent.com/73950780/119861251-769bb100-bf17-11eb-806f-52d8b7d03861.png)


The ViewerSate class stores data for the viewer. Name of the current floor (viewerState.floor), current image number (viewerState.imageNum), current WGS 84 coordinates(viewerState.loc) and current view (viewerState.view) are obtained from this class.

The onPointerDown function is triggered when moving the panorama. The coordinates of the mouse (event.clientX, event.clientY) and view longitude and latitude (viewerViewState.lonov, viewerViewState.latov) are updated in this function.

Description for a used third-party library and information about license are stored in LibraryInfo.

The onDocumentMouseWheel function updates current view and panorama view characteristics, including longitude, latitude and field of view (lonov, latov, fov).

ViewerVersionAPI Class stores versions of the API and viewer.

Changing the floor is achieved by two HTML buttons and a dropdown menu in the frontend. In the backend, viewerPanoAPI.display and viewerMapAPI.redraw functions are triggered. 

Moving between panoramas is achieved by the onDoubleClick and viewerAPI.move functions. The information for the current panorama is updated.
