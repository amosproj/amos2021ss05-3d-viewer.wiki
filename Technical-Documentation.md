
**Acronyms and/or Abbreviations**

![](https://user-images.githubusercontent.com/73950780/119573179-3243d000-bdb4-11eb-9e8b-6b4d027752a6.JPG)







This document provides technical information about the 3D Panorama viewer architecture overview.
The Architecture overview describes the various components and interfaces within the Software and how they are linked to each other. Below is the Back and Front-end development architecture component of the 3D Panorama viewer Software.

**1. Runtime Components**

![](https://user-images.githubusercontent.com/73950780/119571362-8d27f800-bdb1-11eb-9c91-eb18b63ada41.jpg)


The runtime components of this project has JavaScript as the programming language. Visual Studio Code which is a free-ware source code editor made by Microsoft for Windows was used(Can use any Code editor). The Visual Studio code, linked with Three.js, a cross-browser JavaScript library and application programming interface, which is used to create and display animated 3D computer graphics in a web browser using WebGL, acts as the framework. The source code is hosted in a repository on GitHub. WebGL is the API that allows the images to be displayed.

Cascading Style Sheets (CSS) is used to layout and Structure HTML web pages. Lastly, to be able to view the 3D panorama, a Live Server, which is a Plug-in that is installed on the Visual Studio(Code editor used for this project), is used to visualize the various functions of the Software on a selected Browser.




**2. Code Components**

![](https://user-images.githubusercontent.com/73950780/119571712-fc055100-bdb1-11eb-98dc-bcafb0696dd1.JPG)


1. The Customer inputs ID and password. Then the authentication processing entity processes the request and provides the grant as feedback to the customer, making operation on the system.

2. When the customer presses the arrow direction on the picture by mouse, it is handled by the forward and backward processing function. The customer gets a new position and a new plot. Finally, the customer will go forward or backward in the 3d space.

3. When the customer clicks upstairs or downstairs, the triggered data is transferred to the changing floor module, which sends a new position to the customer by changing the floor. Besides, the data, such as longitude and latitude, etc are passed to ViewerState, which stores the data from changing the floor. Then the customer can see position information and angle information with the help of the ViewState module. Furthermore, the data stored in ViewState will be shared with ViewerVersion.

4. If the customer drags the mouse, the angle is calculated without changing the current position in the 3d panorama.

5. When the customer requires License information, the request is processed by ViewerLibLicense, which provides the right version to the customer.

6. If a mouse wheel is applied, then the customer gets the view of zoom-in and zoom-out with the processing entity of onDocumentMouseWheel.

7. ViewerVersion module gets the data from ViewerAPI and ViewerState, providing the version of ViewerAPI to the customer.




