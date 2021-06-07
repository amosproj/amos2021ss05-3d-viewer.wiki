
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


****[Setting up a New 3D Panorama Viewer Model](https://github.com/amosproj/amos-ss2021-3d-viewer/wiki/Technical-Documentation)****

The 3D viewer is for panoramic images and interactive virtual view. This Panorama Viewer is based upon HTML, Live Server, CSS, and WebGL technology. You can open any image, file to view from your computer or your Google Drive.
The data ("model") to be displayed by a pano-based 3D-Viewer is contained in a folder and its subfolders and transmitted by a web server to the web browser.
The root folder of the model (accessible through the baseUrl ) contains the following files and sub folders:

* **data.json:** Metadata of the panorama image locations
* **0:** Sub folder for first group of panorama images (0 ... 99)
* **1:** Sub folder for second group of panorama images (100 ... 199)
* **2:** Sub folder for second group of panorama images (200 ... 299)
* **(n):** Sub folder for last group of panorama images ( * 100 ...)
* **map(i).png:** Floor map image

**Image Group Folder**

The necessary images to display panorama images for different locations were grouped in different folders to avoid oversized directories on the web server.The necessary images for a panorama image location (imageNum) (as defined by«data.json») are stored in a folder (groupName). The (groupName) is created as follows:

The integer (imageNum) is divided by 100 and rounded down to the next integer less than or equal to the result of the division.The image group folder (e.g. 0) contains the following files for each panorama image location (imageNum):


* **(imageNum)r3.jpg:** Panorama image in the highest resolution (HD; e.g. 8192×4096)

* **(imageNum)r2.jpg:** Panorama image in half resolution (SD; e.g. 4096×2048)

* **(imageNum)r1.jpg:** Panorama image in quarter resolution (e.g. 2048×1024)

* **(imageNum)r0.jpg:** Panorama image "thumbnail" in lowest resolution (grayscale; e.g.1024×512)

* **(imageNum)d.png:** 24 bit depth map of panorama (RGB format: red channel contains the least significant bits, blue channel contains the most significant bits; e.g. 1024×512)

* **(imageNum)d.webp:** 24 bit depth map of panorama (WebP lossless format: red channel contains the least significant bits, blue channel contains the most significant bits; alpha channel is ignored; e.g. 1024×512) This alternative shall only be used if supported by the browser.


**Metadata of Panorama Image Locations**

The file (data.json) contains the metadata defining the panorama image locations. This file is in JSON format.

**Root Object**

The metadata is contained in the root object with the following names:
* **"images"(array):** Images Array
* **"lon0"(number):** Reference longitude of model (WGS 84)
* **"lat0"(number):** Reference latitude of model (WGS 84)
* **"floors"(object):** Floors Object

**Images Array**

The images array contains one entry per panorama image. The first entry corresponds to (imageNum) 0.Each entry is an array with the following entries:

* **0(number):** Longitude of panorama (WGS 84
* **1(number):** Latitude of panorama (WGS 84)
* **2(number):** Z coordinate of panorama (in meters; e.g. Height above ground level)
* **3(number):** Real part of orientation quaternion;  
* **4(number):** 1st imaginary part of orientation quaternion;  
* **5(number):** 2nd imaginary part of orientation quaternion;  
* **6(number):** 3rd imaginary part of orientation quaternion;  
* **7(number):** Floor coordinate of panorama (in meters; differing from the above mentioned Z coordinate)

**Floors Object**

The names in the floors object are floor names.The floors object contains one named object as value per floor name.The named object per floor contains the following names:

* **"i"(array):** Array describing contained images
* **"map"(object):** Floor map data
* **"z"(number):** Z coordinate of floor (in meters)

**Array describing contained Images**

The array describing contained images describes sequences of images contained in this
floor. Each entry is a pair (realized as array) with the following entries:

* **0(number):** Smallest (imageNum) in sequence
* **1(number):** Biggest (imageNum) in sequence

**Floor map data**

The floor map data contains the following names:

* **"name"(string):** Base name for the floor map image (e.g. "map(i)")
* **"density"(number):** Number of floor map image pixels per meter
* **"width"(number):** Width of floor map image (in pixels)
* **"height"(number):** Height of floor map image (in pixels)
* **"x"(number):** X coordinate corresponding to "lon0" in floor map image (in pixels)
* **"y"(number):** Y coordinate corresponding to "lat0" in floor map image (in pixels)

