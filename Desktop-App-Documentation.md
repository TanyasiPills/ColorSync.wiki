## Introduction
The ColorSync Desktop App provides artists with a powerful and flexible environment for creating and collaborating on digital artwork on desktop platform.

It is built to offer a seamless experience with enhanced performance and ease of use for pc users, over the browser version.

## Features Specific to Desktop

Full-featured drawing canvas with layer support

Custom file explorer for importing files and images

Native file system access for saving/loading projects locally 

Integration with backend for syncing artwork and posts


## Architecture Overview
The ColorSync Desktop App follows a modular and layered architecture, designed for performance and easy maintenance

The desktop client communicates directly with the backend services via REST APIs and Sockets for real-time features

Components
* UI Layer  
  * Renders all visual components (canvas, tools, menus)  
  * Handles user interactions (which are on the UI)  
  * Built with ImGui with OpenGL implementation, while using an own wrapper called Lss

* Render Layer
  * Similar to the UI layer, but only renders in the drawing section and only the canvas and tools
  * Handles user interaction (with the canvas)
  * Built from scratch using OpenGl

* Service Layer
  * Communicates with the backend using REST APIs and SocketIO
  * Handles login, user sessions, browsing and artwork sync
  * Includes auth token management and error handling

## Build & Run

Using the git repository source code and not installing via the installers or through the website you need the following steps:

#### Step 1: Downloading the repository
```
git clone https://github.com/TanyasiPills/ColorSync.git  
```
&nbsp;&nbsp;&nbsp;&nbsp; For only the desktop version, you can use:
```
git clone -b Desktop https://github.com/TanyasiPills/ColorSync.git  
```

#### Step 2: Opening the solution in Visual studio
&nbsp;&nbsp;&nbsp;&nbsp; All widely used Visual Studio version are supported

#### Step 3: Build & Run
&nbsp;&nbsp;&nbsp;&nbsp; From the solution, you can build and run the program itself, or the program with the installer, creating an msi file to install

## Setup
In the settings menu(development menu), the server ip should be set to the ip of the server computer  
![image](https://github.com/user-attachments/assets/9be443f4-939a-4b04-a8f3-cdc4ffbd9db5)
