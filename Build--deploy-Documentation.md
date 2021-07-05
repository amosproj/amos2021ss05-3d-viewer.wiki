# 3D Panorama Viewer | AMOS Project 5

![](https://github.com/amosproj/amos-ss2021-3d-viewer/blob/main/Deliverables/2021-04-20-Final-Logo.png)

* Introduction
* Project repository
* Bill of material
* Build process
* Deployment
* Launching
* Testing
  

## Introduction

The purpose of this Software is to create an easy, user-friendly 3D Panorama viewer which has different functions like zooming in, rotating, switching between panoramas and the use of a mouse or arrow keys to navigate through panoramas. A map is also included to enable the user to know their location whilst moving through the rooms/floors. 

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


# Bill of Material

- [Node.js](https://nodejs.org/en/): JavaScript runtime environment Backend.

- [The three.js NPM package](https://www.npmjs.com/package/three): JavaScript library and API for animated 3D graphics.

- [WebGL Overview - The Khronos Group Inc](https://www.khronos.org/webgl/): JavaScript API for rendering interactive 2D and 3D graphics.

- [License | jQuery Foundation](https://jquery.org/license/): JavaScript library for simple HTML DOM manipulation.

- [Org.w3c.dom (Java Platform SE 8 ](https://docs.oracle.com/javase/8/docs/api/org/w3c/dom/package-summary.html): Web APIs frontend for display Visualizations basics.


# Build Process
## Setup and start the Frontend
  * As the software is written in web technologies (html, css and mostly javascript), the files will be delivered to the end user. 
  * There the browser will compile the javascript, link all the files together and render the final result in the browser window on the user's monitor.

> A new Panorama viewer model can be built by following the Software Architecture overview below:
* [New 3D Panorama viewer model](https://github.com/amosproj/amos-ss2021-3d-viewer/wiki/Technical-Documentation)
  
# Deployment
The codebase includes everything from the HTML index file to minified versions of the javascript libraries in use. Thus the deployment is simply done by copying it on a webserver and have the content delivered via HTTP to the user.

# Launching
 - Any Code Editor can be used .For this project [Visual Studio Code editor](https://code.visualstudio.com/) was used and a Live Server plug-in installed .The Live server enables the viewing of the object. The launch settings can be found in the [index.html](https://github.com/amosproj/amos-ss2021-3d-viewer/blob/main/src/index.html).
- The launch can be done using any common Web browser.

# Testing
- Once the Solution is running in the Browser all the functions mentioned can be tested.  