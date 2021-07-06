# 3D Panorama Viewer | AMOS Project 5

![](https://github.com/amosproj/amos-ss2021-3d-viewer/blob/main/Deliverables/2021-04-20-Final-Logo.png)

* Introduction
* Project repository
* Build process
* Deployment
* Launching
* Testing of functions
  

## Introduction

The purpose of this software is to create an easy, user-friendly 3D Panorama viewer which allows different functions like zooming in/out, rotating, switching between panoramas and the use of a mouse or arrow keys to navigate through panoramas. A map is also included such that the user knows their location whilst moving through the rooms/floors. 

This document provides information on how to build/deploy a 3D Panorama viewer.


## Project Repository
## GitHub organization structure

### Base folder: [/main](https://github.com/amosproj/amos-ss2021-3d-viewer/find/main):

-   **/[deliverables](https://github.com/amosproj/amos-ss2021-3d-viewer/tree/main/Deliverables)**:
     textual deliverables, i.e. documents (PDF, doc, etc.), or software deliverables.
    
-   **/[src](https://github.com/amosproj/amos-ss2021-3d-viewer/tree/main/src)**:
    manages URL generation and versioning of web assets such as CSS, JavaScript files, and starter.html.

-   **/[gitignore](https://github.com/amosproj/amos-ss2021-3d-viewer/blob/main/.gitignore)**:
   is a text file that tells Git which files or folders to ignore in a project
    
-   **/[license](https://github.com/amosproj/amos-ss2021-3d-viewer/blob/main/LICENSE)**:
    this Software is released under the [MIT License](https://github.com/amosproj/amos-ss2021-3d-viewer/blob/main/LICENSE).A short and simple permissive license, with conditions only requiring preservation of copyright and license notices. Licensed works, modifications, and larger works may be distributed under different terms and without source code.
    

##  Folder Structure
### Frontend : [viewer](https://github.com/amosproj/amos-ss2021-3d-viewer)

It includes [CSS](https://github.com/amosproj/amos-ss2021-3d-viewer/tree/main/src/css)(inside PanoViewer div),[js](https://github.com/amosproj/amos-ss2021-3d-viewer/tree/main/src/js/viewer),[libs](https://github.com/amosproj/amos-ss2021-3d-viewer/tree/main/src/libs) and [starter.index.html](https://github.com/amosproj/amos-ss2021-3d-viewer/blob/main/src/index.html).

*  **/[src/js/viewer](https://github.com/amosproj/amos-ss2021-3d-viewer/tree/main/src)**:
  includes the general viewer files
  
*  **/[src/libs](https://github.com/amosproj/amos-ss2021-3d-viewer/tree/main/src/libs)**:
  includes jQuery and Three.js Library files


## Folder Structure

### Backend: [/src](https://github.com/amosproj/amos-ss2021-3d-viewer/tree/main/src/js)

Includes the js files and main.js

# Build Process
## Setup and start the Frontend
  * As the software is written in web technologies (html, CSS and mostly JavaScript), the files will be delivered to the end user. 
  * There the browser will compile the JavaScript, link all the files together and render the final result in the browser window on the user's monitor.

A new model for a pano-based-3D-viewer can be built with the help of the metadata below.

****Folder Structure****

The data ("model") to be displayed by a pano-based 3D-Viewer is contained in a folder and its sub folders and transmitted by a web server to the web browser.

**Root Folder**

The root folder of the model (accessible through the baseUrl) contains the following files and sub folders:



<table>
  <tr>
   <td>data.json
   </td>
   <td>Metadata of the panorama image locations
   </td>
  </tr>
  <tr>
   <td>0
   </td>
   <td>Sub folder for first group of panorama images (0 ... 99)
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>Sub folder for second group of panorama images (100 ... 199)
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>Sub folder for second group of panorama images (200 ... 299)
   </td>
  </tr>
  <tr>
   <td>(n)
   </td>
   <td>Sub folder for last group of panorama images ((n) * 100 ...)
   </td>
  </tr>
  <tr>
   <td>map(i).png
   </td>
   <td>Floor map image
   </td>
  </tr>
</table>



**Image Group Folder**

The necessary images to display panorama images for different locations were grouped indifferent folders to avoid oversized directories on the web server.The   necessary   images   for   a   panorama   image   location  (imageNum)  (as   defined   by data.json) are stored in a folder (groupName). The (groupName) is created as follows:The integer (imageNum) is divided by 100 and rounded down to the next integer less than or equal to the result of the division.The   image   group   folder   (e.g.  0)   contains   the   following   files   for   each   panorama   image location (imageNum):

<table>
  <tr>
   <td>(imageNum)r3.jpg
   </td>
   <td>Panorama image in the highest resolution (HD; e.g. 8192×4096)
   </td>
  </tr>
  <tr>
   <td>(imageNum)r2.jpg
   </td>
   <td>Panorama image in half resolution (SD; e.g. 4096×2048)
   </td>
  </tr>
  <tr>
   <td>(imageNum)r1.jpg
   </td>
   <td>Panorama image in quarter resolution (e.g. 2048×1024)
   </td>
  </tr>
  <tr>
  <td>(imageNum)r0.jpg
   </td>
   <td>Panorama image "thumbnail" in lowest resolution (grayscale; e.g.1024×512)
   </td>
  </tr>
  <tr>
   <td>(imageNum)d.png
   </td>
   <td>24 bit depth map of panorama (RGB format: red channel contains the least significant bits, blue channel contains the most significant bits; e.g. 1024×512)
   </td>
  </tr>
  <tr>
   <td>(imageNum)d.webp
   </td>
   <td>24 bit depth map of panorama (WebP lossless format: red channel contains the least significant bits, blue channel contains the most significant bits; alpha channel is ignored; e.g. 1024×512)This alternative shall only be used if supported by the browser.
   </td>
  </tr>
</table>
 

 
The 24 bit depth maps have a millimeter resolution, i.e. the value 1 corresponds to a depth of 1 millimeter.


****Metadata of Panorama Image Locations****

The file data.json contains the metadata defining the panorama image locations.This file is in JSON format.


**Root Object**

The metadata is contained in the root object with the following names:

<table>
  <tr>
  <td>"images"
   <td>Array
   </td>
   <td>Images Array
   </td>
  </tr>
  <tr>
  <td>"lon0"
   <td>Number
   </td>
   <td>Reference longitude of model (WGS 84)
   </td>
  </tr>
  <tr>
  <td>"lat0"
   <td>Number
   </td>
   <td>Reference latitude of model (WGS 84)
   </td>
  </tr>
  <tr>
  <td>"floors"
   <td>Object
   </td>
   <td>Floors Object
   </td>
  </tr>
</table>

**Images Array**

The images array contains one entry per panorama image. The first entry corresponds to(imageNum)0.Each entry is an array with the following entries:


<table>
  <tr>
  <td>0
   <td>Number
   </td>
   <td>Longitude of panorama (WGS 84)
   </td>
  </tr>
  <tr>
  <td>1
   <td>Number
   </td>
   <td>Latitude of panorama (WGS 84)
   </td>
  </tr>
  <tr>
  <td>2
   <td>Number
   </td>
   <td>Z coordinate of panorama (in meters; e.g. Height above ground level)
   </td>
  </tr>
  <tr>
  <td>3
   <td>Number
   </td>
   <td>Real part of orientation quaternion;three.js"w coordinate"
   </td>
  </tr>
  <tr>
  <td>4
   <td>Number
   </td>
   <td>1st imaginary part of orientation quaternion;three.js"x coordinate"
   </td>
  </tr>
  <tr>
  <td>5
   <td>Number
   </td>
   <td>2nd imaginary part of orientation quaternion;three.js"y coordinate"
 </td>
  </tr>
  <tr>
  <td>6
   <td>Number
   </td>
   <td>3rd imaginary part of orientation quaternion; three.js"z coordinate"
 </td>
  </tr>
  <tr>
  <td>7
   <td>Number
   </td>
   <td>Floor coordinate of panorama (in meters; differing from the above mentioned Z coordinate)
</td>
  </tr>
</table>


**Orientation**

The orientation of the panorama image relative to east is specified using a quaternion:


![](https://i.postimg.cc/5tvztbpw/Capture0.jpg)


![](https://i.postimg.cc/R0VcXjTf/image.jpg)


**Floors Object**

The names in the floors object are floor names.The floors object contains one named object as value per floor name.The named object per floor contains the following names:


<table>
  <tr>
  <td>"i"
   <td>Array
   </td>
   <td>Array describing contained images
   </td>
  </tr>
  <tr>
  <td>"map"
   <td>Object
   </td>
   <td>Floor map data
   </td>
  </tr>
  <tr>
  <td>"z"
   <td>Number
   </td>
   <td>Z coordinate of floor (in meters)
</td>
  </tr>
</table>


**Array describing contained Images**

The array describing contained images describes sequences of images contained in thisfloor.Each entry is a pair (realized as array) with the following entries:

<table>
  <tr>
  <td>0
   <td>Number
   </td>
   <td>Smallest (imageNum) in sequence
   </td>
  </tr>
  <tr>
  <td>1
   <td>Number
   </td>
   <td>Biggest (imageNum) in sequence
</td>
  </tr>
</table>


**Floor map data**

The floor map data contains the following names:

<table>
  <tr>
  <td>"name"
   <td>String
   </td>
   <td>Base name for the floor map image (e.g. "map(i))
   </td>
  </tr>
  <tr>
  <td>"density"
   <td>Number
   </td>
   <td>Number of floor map image pixels per meter
   </td>
  </tr>
  <tr>
  <td>"width"
   <td>Number
   </td>
   <td>Width of floor map image (in pixels)
</td>
  </tr>
  <tr>
  <td>"height"
   <td>Number
   </td>
   <td>Height of floor map image (in pixels)
</td>
  </tr>
  <tr>
  <td>"x"
   <td>Number
   </td>
   <td>X coordinate corresponding to "lon0" in floor map image (in pixels)
</td>
  </tr>
<tr>
  <td>"y"
   <td>Number
   </td>
   <td>Y coordinate corresponding to "lat0" in floor map image (in pixels)
</td>
  </tr>
</table>


# Deployment
The codebase includes everything from the HTML index file to minified versions of the JavaScript libraries in use. Thus the deployment is simply done by copying it on a webserver and have the content delivered via HTTP to the user.

# Launching
 - Any Code Editor can be used .For this project [Visual Studio Code editor](https://code.visualstudio.com/) was used and a Live Server plug-in installed .The Live server enables the viewing of the object. The launch settings can be found in the [index.html](https://github.com/amosproj/amos-ss2021-3d-viewer/blob/main/src/index.html).
- Launching can be done using any common web browser.

# Testing of functions
- Once the Solution is running in the Browser all the functions mentioned can be tested.  