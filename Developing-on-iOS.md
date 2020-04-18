Developing on IOS

## open terminal in the project folder.

  ## clone the project
  git clone <project-url.git>

  ## install node_module
  npm install or yarn install

  ## automatic way for installing native dependencies 
  react-native link

  ## install pod on ios folder
  cd ios && pod install && cd ..
    
  ## run your Application
  react-native run-ios or yarn ios

  ## run the packager
  react-native start

  ## --You may get an error from the above command like below:

      ~Found Xcode project TestProject.xcodeproj
      xcrun: error: unable to find utility "instruments", not a developer   
      tool or in PATH

      ~Command failed: xcrun instruments -s
      xcrun: error: unable to find utility "instruments", not a developer 
      tool or in PATH

   ## --To resolve the ERROR
     Check whether the Xcode command line tools are installed on your Mac:
        1) Start Xcode on the Mac.
        2) Choose Preferences from the Xcode menu.
        3) In the General window, click the Locations tab.
        4) On the Location window, check that the Command Line Tools option shows the Xcode version (with which the       Command Line Tools were installed). This means that the Xcode Command Line Tools are already installed and you do not need to install them.

        If the Xcode Command Line Tools are not installed:
        In this case, the Command Line Tools option does not show the Xcode version. You can install the Xcode command-line tools following ways:

           1) Start Xcode on the Mac.
           2) Choose Preferences from the Xcode menu.
           3) In the General panel, click Downloads.
           4) On the Downloads window, choose the Components tab.
           5) Click the Install button next to Command Line Tools.
           6) You are asked for your Apple Developer login during the install process.

   ## Run the App on IOS simulator

    react-native run-ios or yarn ios
