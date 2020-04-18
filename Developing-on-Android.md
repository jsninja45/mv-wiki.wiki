 Developing on Android 

## Prerequisites

  Assuming you have the Android SDK installed, run android to open the Android SDK Manager.

  Make sure you have the following installed:

   1) Android SDK version 28 (compileSdkVersion in build.gradle)
   2) SDK build tools version 28.0.3 (build tools version in build.gradle)
   3) Android Support Repository >= 28 (for Android Support Library)
   4) Android NDK (download links and installation instructions below)

## Point Gradle to your Android SDK:

## Step 1: Set environment variables through your local shell.

  Note: Files may vary based on shell flavor. See below for examples from common shells.

  https://redfinsolutions.com/blog/creating-bashprofile-your-mac


> * bash: .bash_profile or .bashrc
> * zsh: .zprofile or .zshrc
> * ksh: .profile or $ENV

  Example:
    export ANDROID_SDK=/Users/your_unix_name/android-sdk-macosx

## Step 2: Create a local.properties file in the android directory of your react-native app with the following contents:

  Example:
    SDK.dir=/Users/your_unix_name/android-SDK-macOS

  Download links for Android NDK

    Mac OS (64-bit) - http://dl.google.com/android/repository/android-ndk-r17c-darwin-x86_64.zip
    Linux (64-bit) - http://dl.google.com/android/repository/android-ndk-r17c-linux-x86_64.zip
    Windows (64-bit) - http://dl.google.com/android/repository/android-ndk-r17c-windows-x86_64.zip
    Windows (32-bit) - http://dl.google.com/android/repository/android-ndk-r17c-windows-x86.zip

## open terminal in the project folder and run project.

  git clone https://github.com/GetStream/react-native-example
  npm install or yarn install
  react-native link

  ## run your Application
  react-native run-android or yarn android

  ## clean build folder 
     # Windows 
        gradlew clean
     # Linux & Mac
        ./gradlew clean

  ## If android X nullable Error face then run the command
      npx jetify     



Building from Android Studio

From the Welcome screen of Android Studio choose "Import project" and select the android folder of your app.

You should be able to use the Run button to run your app on a device. Android Studio won't start the packager automatically, you'll need to start it by running npm start on the command line.


