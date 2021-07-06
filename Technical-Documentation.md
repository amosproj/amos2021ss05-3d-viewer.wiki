# Technical Documentation
### AMOS Project 5

![image](https://raw.githubusercontent.com/amosproj/amos-ss2021-3d-viewer/main/Deliverables/2021-04-20-Final-Logo.png)


## Table of Contents

1. [Introduction](#1--introduction)
    1. [Purpose](#11-purpose)
    2. [Scope](#12-scope)
    3. [Glossary](#13-glossary)
2. [Architecture Description](#2--architecture-description)
    1. [URL pointing to the data model](#21-url-pointing-to-the-data-model)
    2. [Embedding Viewer to custom html pages as an iframe](#22-Embedding-Viewer-to-custom-html-pages-as-an-iframe)
    3. [Overview of Functionality and API endpoints](#23-overview-of-functionality-and-api-endpoints)
    4. [Add custom elements with user interaction to scene](#24-add-custom-elements-with-user-interaction-to-scene)
3. [Technology Overview](#3--technology-overview)
    1. [Technology Stack](#31-technology-stack)


## 1.  Introduction

### 1.1 Purpose

This document provides technical information about the 3D Panorama viewer. It illustrates the various components and their relationships to each other. With the help of this document, developers will be able to better understand the software's front-end and back-end interfaces and integrate them into their own projects.

### 1.2 Scope

The Software is being developed by students of Friedrich Alexander University as part of their master’s degree programs. It will enable the “Computer Science Department” within the university to display their exhibitions online, for the 50th-anniversary celebration of the department.

### 1.3 Glossary

<table>
  <tr>
   <td>API
   </td>
   <td>Application Programming Interface, a set of protocols or standards for communicating with web-based applications
   </td>
  </tr>
  <tr>
   <td>HTML
   </td>
   <td>Hypertext Markup Language is the standard markup language for Web pages
   </td>
  </tr>
  <tr>
   <td>CSS
   </td>
   <td>Cascading Style Sheets is the language to style an HTML document
   </td>
  </tr>
  <tr>
   <td>JavaScript
   </td>
   <td>The programming language used extensively in website development
   </td>
  </tr>
  <tr>
   <td>WebGL
   </td>
   <td>Web Graphics Library is a JavaScript API for rendering high-performance interactive 3D and 2D graphics within any compatible web
   </td>
  </tr>
  <tr>
   <td>VS Code
   </td>
   <td>Visual Studio code is a editor redefined and optimized for building and debugging modern web and cloud applications
   </td>
  </tr>
  <tr>
   <td>GitHub
   </td>
   <td>A provider of Internet hosting for software development and version control using Git
   </td>
  </tr>
  <tr>
   <td>FOV
   </td>
   <td>Field of View - How many angles of view a 2D Projection shows
   </td>
  </tr>
</table>


## 2.  Architecture Description

All diagrams are simplifications of the codebase in order to better explain the most important aspects.

### 2.1 URL pointing to the data model

The ‘baseURL’ pointing to the root directory of the panorama data model, that should be displayed, can be in one of two formats. Either a relative local path (‘./assets/’) to the ‘src’ folder, or a CORS enabled server that provides the panorama data via http(s).

### 2.2 Embedding Viewer to custom html pages as an iframe

Assuming you have an [iframe](https://developer.mozilla.org/de/docs/Web/HTML/Element/iframe) html element in your webpage, and all the 3D panorama viewer files (contained in the ‘src’ folder) available. The steps needed to link the viewer with a given data model URL to the iframe are as follows:

1. set the property window.parent.callback to a function that 
    1. takes a `ViewerWindow` object, and the viewerAsync method
    2. calls the `viewerAsync` method with the baseURL as first parameter, and a callback function as second parameter. The callback gets the `ViewerAPI` Object once the viewer is loaded
2. set the iframe’s ‘src’ attribute to `.../src/index.html?onload=window.parent.callback`  (for example via [getElementById](https://developer.mozilla.org/de/docs/Web/API/Document/getElementById) and [setAttribute](https://developer.mozilla.org/de/docs/Web/API/Element/setAttribute)). Of course appended by your own path to the ‘src’ folder.

### 2.3 Overview of Functionality and API endpoints

![ViewerAPI diagram](https://user-images.githubusercontent.com/6943640/124604072-dcf6e600-de6a-11eb-9e8e-1795a7f19c3b.png)

As described earlier, the `viewerAPI` object, controlling all aspects of the viewer, will be available once it's loaded in the callback function passed to `viewerAsync`.

The `ViewerAPI` class itself provides functionality to subscribe listener functions which receive _floor_, _moved _and _viewed_ events. It can also convert coordinates from [WGS84](https://de.wikipedia.org/wiki/World_Geodetic_System) format to local Three.js scene coordinates and vice versa, as well as display the panorama closest to given global coordinates.

Much further API integration can be found through the various attributes. Especially the `pano` attribute controlling the Panorama Viewer, and the `map` attribute controlling the 2D Map. Custom layers can be added to both, for example by a plugin integrating to our viewer, specifically to add custom elements. 

If the user of the API is less interested in the user interaction and displaying part, and rather wants to interact with the data in the model, the `image` and `floor` properties provide endpoints that help with this. Both the `FloorAPI` and the `ImageAPI` have an `all` method that will call the callback function with their `floors` or `images` attributes respectively. As well as that only the current Floor/Image can be requested, and also set.

### 2.4 Add custom elements with user interaction to scene

![EventMesh EventLayer diagram](https://user-images.githubusercontent.com/6943640/124604659-70301b80-de6b-11eb-840f-fab6a9e46099.png)

In section [2.2](#22-embedding-viewer-to-custom-html-pages-as-an-iframe) it was mentioned in the last sentence of part 1.ii that the central ViewerAPI Object will be available in the defined callback function (second parameter to viewerAsync). This is where all integration to the viewer via the API has to happen.

The most prominent and useful thing a developer can integrate into the viewer is custom 3D Objects. These have to be `THREE.Mesh` objects in the first place, so they can have basically any form, color, shape, or texture, but furthermore, they can have different custom user interaction functions. The viewer takes care of calling these according to the correct user input. With this integration, an object could be added that changes color on click, or displays an infobox whenever hovering over. The namespace of these was chosen to be prefixed by `vwr_` because the THREE js codebase currently does not contain the letter combination 'vwr'.

The only necessary function to implement is `vwr_oncontext`, which is called on right mouse click, and integrates into the jQuery context menu handling. The `ViewerContextItem` class follows the jQuery [context menu items](https://swisnl.github.io/jQuery-contextMenu/docs/items.html) standard. All other `vwr_` functions are optional to implement, but once a _starter_ function like `vwr_onpointerenter` is added, it's expected that all other related listeners are also available (for example `vwr_onpointerleave`).

An example of this integration can be found in the `TestViewerAPI` class. For this, simply import the class and create the according object in the part described before ([2.2.1.b last sentence](#22-embedding-viewer-to-custom-html-pages-as-an-iframe)), then you can add `eventMeshTest`'s, which create spheres in the scene. The position and implemented `vwr_` functions can be specified in the parameters.


## 3.  Technology Overview

### 3.1 Technology Stack

A Tech Stack refers to the set of tools used to develop the 3D viewer application. It consists of software applications, frameworks, and programming languages that execute some code or perform specific actions in the program. 

The following tools were used for the 3D Viewer backend and frontend development:

* **Programming Languages:**
    * _JavaScript (Backend):_ An object-oriented and high-level programming language mostly used in developing websites, which also allows you to use third-party libraries.
    * _HTML (Frontend):_ A markup language to describe the structure and information of the website.
    * _CSS  (Frontend):_ stylesheet to control the style, font, color, and background of the website.
* **Frameworks:** 
    * _Three.js:_  JavaScript library for creating and displaying 3D objects as our goal is to build a 3D Viewer. It is based on WebGL, which is a well-known JavaScript API for interacting with 2D and 3D graphics with high performance and within a compatible web browser.
    * _jQuery:_ A JavaScript library used to handle the JSON file which saves the information of our Panorama. In addition, it is a powerful library to create buttons and dropdown lists so that you could combine JavaScript with HTML and CSS easily.
* **Server providers:**
    * _Apache:_ The Apache HTTP Server is an open-source HTTP server for modern operating systems including UNIX and Windows. Apache is a secure, efficient, and extensible server that provides HTTP services in sync with the current HTTP standards.
* **Version Control Platforms:**
    * _Git:_ Free and open source distributed version control system designed to handle coding projects with efficiency in a trackable manner. 
    * _GitHub:_ An open-source version control platform that allows developers to collaborate by creating their branches, merging in the end, tracking the history of all changes made to the code, and leaving comments under. Also, you can create Kanban boards, to create user stories which describe the tasks that the developers should fulfill and monitor the progress of each user story.
* **Application:** 
    * _Chrome Web Browser Client_: A Chrome Client software is a specific application that’s installed on the end computer, used to communicate to some other piece of software over a network.