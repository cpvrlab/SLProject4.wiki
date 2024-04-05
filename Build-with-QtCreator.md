* All C++ projects can also be built with the platform-independent IDE **QtCreator** from [Qt](http://qt-project.org/). For Windows without Visual Studio download the MinGW version with the GNU toolchain. For Windows, we recommend to build and work with [Visual Studio](https://github.com/cpvrlab/SLProject/wiki/Build-on-Windows-with-VisualStudio).
* [Clone the SLProject GIT repository](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice. **Warning for Windows**: Make sure that the path where you clone the project into is **NOT** longer than 256 characters.
* Install the latest [CMake](https://cmake.org/). You need at least CMake Version 3.3.
* Open the _QtCreator IDE_.
* Choose **Open File or Project...** and select the top-level _CMakeLists.txt_ file in the SLProject root folder.
* **Set build configurations**: Uncheck all except the **Debug** and the **Release** configuration. Change the build directories into the _SLProject_ folder. Press **Configure Project**:
![QtCreatorConfigurations](http://cpvrlab.github.io/SLProject_doc/images/SLProject-QtCreator1.png)
* **Parallel build**: Open the **Project Settings** on the left toolbar. Expand the **Build Steps**. In the field **Tool Arguments** enter **-j8**. This guides the make process to build the project in parallel with 8 threads. Choose the _app-Demo-SLProject_ as Target to build.
![QtCreatorParallelBuild](http://cpvrlab.github.io/SLProject_doc/images/SLProject-QtCreator2.png)
* **Start Application**: Click on the **green run button** to start the selected application. You can select there the application and configuration to start as well:
![QtCreatorStartApplication](http://cpvrlab.github.io/SLProject_doc/images/SLProject-QtCreator3.png)
  * After closing the welcome dialogue you can open with the menu _File > Load Demo Scenes_ many different scenes that demonstrate the features of SLProject.
* **Problem on MacOS-Arm64**: If you get the error `Library not loaded: /opt/homebrew/opt/ffmpeg/lib/libavcodec.60.dylib` you have to additionally install FFMPEG. You best do this with [brew](https://brew.sh/). You then can install ffmpeg with: `brew install ffmpeg`.