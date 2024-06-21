## Requirements
- an iPhone or an iPad
- an Apple ID and a free developer account
- Xcode
- CMake &ge; 3.15 ([Download](https://cmake.org/download/))

## Building and Running
1. [Clone the Git repository](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice.
2. Open Xcode.
3. Add your Apple ID to Xcode if you haven't done that yet.
    1. Go to `Xcode > Settings... > Accounts`.
    2. Click the `+` button in the bottom-left corner, select `Apple ID` and click `Continue`.
    3. Log in with your Apple ID.
4. Copy your development team ID.
    1. Open the app `Keychain access`.
    2. Go to `login > Certificates`.
    3. Double click on your Apple developer certificate (e.g. Apple Development: youremail@nothing.com (123456)).
    4. In the popup window, copy (only) the ID in the line `Organisational Unit`. This is your development team ID.
5. Open a terminal in the SLProject root directory and run the following commands (insert your development team ID at the placeholder):
    ```sh
    cd scripts
    ./generate_xcode_project_ios.sh <Your development team ID>
    ```
6. In Xcode, open `<SLProject root directory>/build_ios/SLProject.xcodeproj`.
7. In the top bar, select the scheme `app-Demo-SLProject`.
8. Plug in your iPhone or iPad.
9. In the top bar, select your connected device.
10. Click on the start button at the top to install and launch the app on your device.
11. If you get a dialog saying "The request to open ch.bfh.ti.app-Demo-SLProject failed", tell your device to trust your development team.
    1. On your device, go to `Settings > General > VPN & Device Management`
    2. Select `Apple Development: <Your email address>`
    3. Click `Trust "Apple Development: <Your email address>"`
    4. Now try to install and launch the app again

## Building a Different App
1. In the top bar, select the scheme for your app.
   - To build the node demo, select `app-Demo-Node`
   - To build the example app from the [guide to creating a new app](https://github.com/cpvrlab/SLProject4/wiki/Creating-a-New-App), select `app-Example`
2. Build and start again

* Add your apple id to xcode (https://learnappmaking.com/how-to-create-a-free-apple-developer-account/) if have not done that yet.
  * Start Xcode on your Mac
  * Choose the Xcode → Preferences menu and navigate to the Account pane
  * Click the +-button in the bottom-left corner and choose Apple ID
  * Log in with your Apple ID email address and password
  * Transfer your personal developer team-id into the generate_xcode_project_ios_personal.sh script
* Open the app "Keychain Access"
  * On the top left of the window, select "login" under "Keychains" and underneath in "Category" select "Certificates"
  * In the main window double click on your apple developer certificate (e.g. Apple Development: youremail@nothing.com (1234556))
  * In the pop up window, copy (only) the id in the line containing "Organisational Unit". This is your personal developer team id.
  * Transfer you developer team id into the scripts/generate_xcode_project_ios_personal.sh script (e.g. -DXCODE_DEVELOPMENTTEAM="<your_id>")
* Open a terminal, navigate to this directory and run the following commands
  * chmod +x generate_xcode_project_ios_personal.sh
  * ./generate_xcode_project_ios_personal.sh
* Open the xcode project file from directory BUILD_IOS
* Build and install the app. You will get a prompt saying: Could not launch “<app name>"
* On your device: go to Settings/General/Device Management and select "Apple Development: <your email user>". 
  * Select "Trust "Apple Development: <your email user>""
* Back in xcode, build and install the app.
