* All C++ projects can also be built with the platform-independent IDE **CLion** from [JetBrains](https://www.jetbrains.com/clion/specials/clion/clion.html). The advantage is that CLion uses cmake directly and does not create an additional project definition. For Windows, you must also install [Visual Studio](https://github.com/cpvrlab/SLProject/wiki/Build-on-Windows-with-VisualStudio).
* [Clone the SLProject GIT repository](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice.
* **Open the CLion IDE**.
  * Choose _Import Project from Sources_ on the Welcome screen.
  * Select the top-level CMakeLists.txt file in the SLProject root folder.
  * Choose _Open Existing Project_
  * Wait for the configuration to complete.
  * Go to _File > Settings... > Build, Execution, Deployment > Toolchains_ and check what kind of toolchain is active. Under Windows, Visual Studio must be on top.
* **Press the _Hammer Button_** on the top toolbar to build all projects.
  * **Note**: CLion on Windows uses NMake as the default build system. NMake doesn't support parallel builds, which makes the compilation process incredibly slow. It's highly recommended that you switch to a better build system such as [Ninja](https://ninja-build.org/).
    * Go to _File > Settings... > Build, Execution, Deployment > CMake_
    * Add _-G Ninja_ to the CMake options of the Debug configuration
* **Press the _Run Button_** on the top toolbar to run the selected app|configuration.
* The CLion defines by default only the _Debug_ configuration. The Release configuration has to be added manually:
  * Go to _File > Settings... > Build, Execution, Deployment > CMake_
  * Press the _+_ button to add a new configuration (CLion automatically chooses the Release configuration)
  * Add the CMake option _-G Ninja_ if you use Windows and want to run parallel builds
  * Press _OK_
* **To run the demo application** set the _app_Demo_SLProject | Release_ as the _startup project_.
  * Press the _Run button_ to start the app.
  * After closing the welcome dialogue you can open with the menu _File > Load Demo Scenes_ many different scenes that demonstrate the features of SLProject.

## Building with Clang on Windows
* SLProject can also be built using [the Clang compiler](https://clang.llvm.org/)
* Download and run the latest installer from [the LLVM project on GitHub](https://github.com/llvm/llvm-project/releases) (LLVM-x.x.x-win64.exe)
    * It's recommended that you add Clang to the system path during installation
* In CLion, go to _File > Settings... > Build Execution, Deployment > Toolchains_
  * Press the _+_ button
  * Select _Visual Studio_
  * Rename the toolchain to Clang
  * Change _C Compiler_ and _C++ Compiler_ to the location of clang-cl
      * clang-cl is a drop-in replacement for the Visual Studio compiler, which means it has the same frontend and uses the same ABIs
      * If CLion doesn't automatically find clang-cl, open a terminal, run `where clang-cl` and copy the resulting path (this only works if Clang was added to the system path during installation)
  * Move the toolchain to the top to make it the preferred one
  * Press _OK_