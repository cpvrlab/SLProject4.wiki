* [**Clone the SLProject GIT repository**](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice
* Install the latest [**CMake**](https://cmake.org/). You need at least CMake Version 3.3.
* **Create a build folder** name e.g. _build-MacOS-XCode_ in the SLProject root folder.
  * Open a terminal and go into the build directory.
  * Type _"cmake -G Xcode .."_ to build the project files for the Apple XCode IDE. With _"cmake -G"_ you get all possible other build systems that you could generate the project files for.
  * If you want to build for the new Apple Silicon M1 processors you need CMake Verison 3.19.2 or newer and you have to specify the arm64 architecture as follows: _"cmake -G Xcode -DCMAKE_OSX_ARCHITECTURES=arm64 .."_
* Double click the generated **SLProject.xcodeproj** project file to open the XCode IDE.
* Press Cmd-B to build the **ALL_BUILD** project. It should build all projects without error.
* To run an application you must first set it as the startup program:
![XcodeStartApplication](http://cpvrlab.github.io/SLProject_doc/images/SLProject-Xcode1.png)
* Press the Run button to start the application.
  * After closing the welcome dialogue you can open with the menu _File > Load Demo Scenes_ many different scenes that demonstrate the features of SLProject.