* All C++ projects can also be built with the platform independent IDE **[_Visual Studio Code_](https://code.visualstudio.com/)** from Microsoft. Anyway, for Windows, we recommend to build and work with the full [_Visual Studio_](https://github.com/cpvrlab/SLProject/wiki/Build-on-Windows-with-VisualStudio).
* [Clone the SLProject GIT repository](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice.
* Install the latest [_CMake_](https://cmake.org/). You need at least CMake Version 3.3.
* Install [_Visual Studio Code_](https://code.visualstudio.com/)
* Open _Visual Studio Code_ and install the extension for _C/C++_, _CMake_ and _CMake Tools_.
* With _File/Open..._ choose the SLProject folder. The cmake configuration and generation should automatically start. This can last a minute or so. You will also be asked which of the found compiler toolchains shall be used. After that, a cmake icon appears at the bottom of the left toolbar.
* Click on the cmake icon to show the cmake project structure tree.
* Click on the hammer icon on top of the cmake structure tree. This will build the _app-Demo-SLProject-debug_ executable into the folder named _build_.
* To run the _app-Demo-SLProject_ select the _Run in terminal_ command in the context menu: 
![Run app-Demo-SLProject](http://cpvrlab.github.io/SLProject_doc/images/VSCode_RunInTerminal.png)
* If you choose to _Run with debugger_ you will be asked for a configuration of the debugger. VS Code will propose you one with missing values. It will be stored in _.vscode/launch.json_. You can complete it e.g. as follows:
```c++
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "app-Demo-SLProject-debug",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/app-Demo-SLProject-debug",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": true,
            "MIMode": "lldb"
        }
    ]
}
```
* After closing the welcome dialogue you can open with the menu _File > Load Demo Scenes_ many different scenes that demonstrate the features of SLProject.




