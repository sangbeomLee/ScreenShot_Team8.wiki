# WELCOME TO THE CLI SCREENSHOT WIKI!

## What is CLI ScreenShot Program?
Our program is developed for taking screenshots by using Command Line Interface (CLI). Whole program is written in C Language and using standard WinAPI and OpenCV libraries. Basically we took forked other project in GitHub Repository and improved by adding some features. Current version of the program has following features: 
* Full Screen capturing
* Screenshot saving path changing
* Taking screenshot of selected region with Mouse Dragging

## Full Screen Capturing
Full Screen Capturing feature using WinAPI to create bitmap file from the screen and save that file in 'save' folder by default in .bmp extention

## Screenshot saving path changing
User is able to save screenshot to wanted path by writing full path into Command Line

## Mouse Dragging Feature
Mouse Dragging screen capturing feature uses OpenCV to take a mouse events and work with screenshot image. Simply it is creating a window and loading full screen capture to it with lowered brightness. Window is showing at the same position as your screen before capturing. While the user clicked and holding left mouse button, program will draw rectangles with beginning point when mouse was clicked and untill it is moving. Rectangle area restoring brightness of image that was lowered before. To make program look like live-drawing, program creates buffer image and updating showing image when mouse is moved. As soon as user releases left mouse button program stops drawing rectangles and saving image of selected area.
