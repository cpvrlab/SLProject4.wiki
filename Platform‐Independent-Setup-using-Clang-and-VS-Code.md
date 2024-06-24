## Why?
[Clang](https://en.wikipedia.org/wiki/Clang) is a compiler that runs on and generates code for Windows, Linux, and macOS. Clang is a drop-in replacement for each platforms "native" compiler (Microsoft Visual C++ on Windows, GCC on Linux, and AppleClang on Apple devices) because it provides a compatible command-line interface and emits compatible code. For example, you can mix Windows libraries built with MSVC and Clang and use the linker of either toolchain to produce the final binary. Using the same compiler on every platform is convenient because you get the same command-line options, error messages, quality of generated code, bugs, etc.

[VS Code](https://en.wikipedia.org/wiki/Visual_Studio_Code) is a cross-platform editor developed by Microsoft. VS Code is heavily customizable, depending on official or community-developed extensions for most of its functionality. You get the extensibility of something like Vim together with a graphical interface that comes close to full-blown IDEs. Language support in VS Code is generally implemented using [language servers](https://microsoft.github.io/language-server-protocol) that provide features like code completion, go to definition, renaming, etc. to the editor. For C/C++, a very popular language server is [clangd](https://clangd.llvm.org), which of course integrates seamlessly with Clang.

## Requirements

### Windows
- A Clang/LLVM toolchain ([Latest release](https://github.com/llvm/llvm-project/releases/latest))
- Visual Studio Build Tools ([Download](https://visualstudio.microsoft.com/downloads/?q=build+tools))
- VS Code ([Download](https://code.visualstudio.com/download))

### macOS
- Xcode (Apple's fork of Clang called AppleClang comes with Xcode)
- VS Code ([Download](https://code.visualstudio.com/download))

### Linux
- A Clang/LLVM toolchain ([Guide for Ubuntu](https://ubuntuhandbook.org/index.php/2023/09/how-to-install-clang-17-or-16-in-ubuntu-22-04-20-04))
- VS Code ([Download](https://code.visualstudio.com/download))

## Setup
1. [Clone the Git repository](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice.
2. Open the project in VS Code:
    - On macOS and Linux: Start VS Code, go to `File > Open Folder...`, and select the SLProject root directory
    - On Windows: Open a [Developer Powershell](https://learn.microsoft.com/en-us/visualstudio/ide/reference/command-prompt-powershell?view=vs-2022) so Clang can find your MSVC toolchain and enter `code <Your SLProject root directory>`
3. Install and enable the following extensions:
    - [C/C++ by Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
    - [clangd by LLVM](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd)
    - [CMake Tools by Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
4. Open the command palette (`Ctrl + Shift + P`) and enter `CMake: Scan for Kits`
5. In the command palette, enter `CMake: Select a Kit` and select the Clang/LLVM toolchain:
    - On Windows, select `Clang-cl <version> x86_64-pc-windows-msvc`
        - Make sure you select `Clang-cl` and not `Clang`!
        - Example: `Clang-cl 18.1.6 x86_64-pc-windows-msvc`
    - On macOS, select `Clang <version> <architecture>-apple-darwin<version>`
        - Example: `Clang 15.0.0 arm64-apple-darwin-23.4.0`
    - On Linux, select `Clang <version> <architecture>-unknown-linux-gnu`
        - Example: `Clang 17.0.0 x86_64-unknown-linux-gnu`
6. Run the command `CMake: Configure`

## Running
1. Open the command palette and enter `CMake: Set Debug Target`
2. Select `app-Demo-SLProject` to run the SLProject demo application
3. Run the command `CMake: Debug` to build and launch the application