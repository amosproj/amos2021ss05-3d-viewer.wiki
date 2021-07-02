# Introduction

This document provides supporting information for users on how to use the 3D Panorama viewer. It illustrates the various components and their relationships with each other. With the help of this document, users are able to understand how to access and apply this web application.


# User Guide

The 3D Panorama Viewer Web Application applies technology-based solution with primary functions that enables:

- [Access 3D Viewer directly through browser](#access-3d-viewer)   
- [Rotation of the Panorama](#rotation-of-the-panorama)  
- [Zoom-in / out of the Panorama](#zoom-in-and-out-of-the-panorama)  
- [Nearest Location of Panorama / Movement between Panorama](#nearest-location-of-panorama-and-movement-between-panorama)
- [Change of floor](#change-of-floor)
- [Floor Map](#floor-map)
- [ivPointsLayer™](#ivpointslayer)



## Access 3D Viewer

This 3D Viewer web application can be easily accessed via https://50-jahre-informatik.cs.fau.de.   
Chrome and Microsoft Edge are recommended for accessing this web application. The data(model) to be displayed by the Panorama viewer is stored in the web server and transmitted to the web browser. **_Fig 1._** shows the start page of the 3D Viewer.



![image](https://user-images.githubusercontent.com/34005236/124004889-bfdc9600-d9d8-11eb-8e3e-31561559618e.png)
**_Fig 1. Start Page of the 3D Viewer._**
****



## Rotation of the panorama

With the mouse or touch-pad, one can move in any direction in the panorama at a normal speed and view the room. You just hold the mouse and move in any direction you want. You are also able to determine your location on the map so that you don’t get lost. See **Fig 2.**

![image](https://user-images.githubusercontent.com/34005236/124006547-b3593d00-d9da-11eb-948d-2431aef92b2c.png)
**_Fig 2. Rotation of the Panorama._**
****



## Zoom-in and out of the Panorama

The function of zooming and viewing an image from a distance is also present. You can zoom the image whiles the person is static. You just have to scroll while using the mousewheel. The good part is that the zooming goes in the direction you want, meaning you have control of the area you want to zoom without the camera changing its view. See **Fig 3.**

![image](https://user-images.githubusercontent.com/34005236/124006773-f1566100-d9da-11eb-9a38-563fda834483.png)
**_Fig 3. Zoom in / out of the Panorama._**
****


## Nearest Location of Panorama and Movement between Panorama

When moving the mouse, the nearby panorama will show up on the floor with an X. You can double click your mouse whenever there's an X shows up to move to your desired place. Be careful that the closer your mouse is to the floor, the easier to get more nearby panoromas show up. In addition, the panoramas behind the walls won't show up, so you should always walk through normal passage. See **Fig 4.**

![image](https://user-images.githubusercontent.com/34005236/124006998-337fa280-d9db-11eb-9273-d7fd58c0e78e.png)
**_Fig 4. Nearest Location of Panorama / Movement between Panorama_**
****

## Change of Floor

Now, the button control part. As you can see, there's three button about the small map. On the left, there's a dropdown list showing different floors. You can choose your desired floor and switch to it just by one click. On the right side, there are _floor_ _up_ and _floor_ _down_ buttons, you can choose to go up or down one floor. Remember, when you are on the highest floor, the _floor_ _up_ button will be disable, and when you are on the lowest floor, the _floor_ _down_ button will be disable! See **Fig 5.**

![image](https://user-images.githubusercontent.com/34005236/124008252-8574f800-d9dc-11eb-97bb-f8a25c528567.png)  
**_Fig 5. Change of Floor_**
****


## Floor Map

### Basic control
Under the button control, you can see a small map or you can call small window, which contains the plane figure of the current floor. At the left top side, you can use the _+_ and _-_ button to zoom in and out to get to know better the floor sturcture, of course, using your mousewheel to zoom is also possible. **Fig 6.** shows when you zoom in the small map.

![image](https://user-images.githubusercontent.com/34005236/124008978-557a2480-d9dd-11eb-90f6-2edc6951afe9.png)  
**_Fig 6. Floor Map._**
****

### Full Screen Mode
Next is the _Full Screen_ button in the small map, which you can view the map in the full screen mode, and close the full screen mode by the _Close Full Screen_ button or the esc button on your keyboard. In addition, when you hold your mouse and move on the small map, you will see different part of the plane figure. **Fig 7** shows when you use full screen mode.

![image](https://user-images.githubusercontent.com/34005236/124009810-5495c280-d9de-11eb-9ffc-561102c713e0.png)
**_Fig 7. Full Screen Mode of the Map._**
****

### Viewing Direction, Standing Location and Fast Movement
The last part of the small map is the red triangle and the dots. The red triangle shows which direction you are looking at. You can experience more precise direction in the floor when viewing the panorama. See **Fig 8** 
For the dots, the red dot is the panorama that you are current at, while the black dots are the other panoramas on this floor. You could jump to any place you want on the floor immediately by double clicking the closest black dot. See **Fig 9.** 

![image](https://user-images.githubusercontent.com/34005236/124010830-a2f79100-d9df-11eb-8d1f-9016d2e8ba74.png)
**_Fig 8. Viewing Direction of the User._**

![image](https://user-images.githubusercontent.com/34005236/124011100-ed790d80-d9df-11eb-9190-ae2e7af341d8.png)
**_Fig 9. User Standing Location and Fast Movement by Map._**
****

<add right click list>

<add raycaster>

## ivPointsLayer

### Overview
ivPointsLayer™ is a plugin for displaying and managing specific items in the room. The 3D Viewer with the plugin already installed can be accessed via https://50-jahre-informatik.cs.fau.de/FAU_POIs/.  
Different functions are available to the user by controlling the menu located on the top of the Panorama. See **Fig 10.** 

![image](https://user-images.githubusercontent.com/51960333/124298882-14a91980-db5d-11eb-8836-3c0e66e7d621.png)  
**_Fig 10. ivPointsLayer™ Overview._** 

### Control Menu
At the top left of Panorama there is a control menu. Click on the first button to call out the settings menu. Click on the second button to toggle full screen. Click on the third button to show or hide the additional information. click on the fourth button to show or hide the operating instructions. the fifth and sixth buttons are used to import or export json data. The seventh button is used to hide the menu. See **Fig 11.** 

![image](https://user-images.githubusercontent.com/51960333/124298899-18d53700-db5d-11eb-811f-41f1aed15f7f.png)  
**_Fig 11. Control Menu._** 

### List Menu
At the top right of the panorama there is a "liste" button. By clicking on this button a number of pre-defined viewing points will be displayed and by clicking on them the user will be taken to different locations in the room. A description of the items placed in these locations is shown in the menu in the bottom left hand corner of the panorama. From this menu the user can change the status of the item, which includes: "In operation", "Malfunction" and "Under repair". See **Fig 12.** 

![image](https://user-images.githubusercontent.com/51960333/124298924-1f63ae80-db5d-11eb-9c82-ed03b5e109d9.png)
**_Fig 12. List Menu._**
****


Welcome to the amos-ss2021-3d-viewer wiki!
