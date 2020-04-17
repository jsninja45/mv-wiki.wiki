React Native ~ iOS Deployment


iTunes Connect

: Configuring an App in iTunes Connect
iTunes Connect is a suite of web-based tools for, among other things, managing iOS applications on the App Store. A .iOS application will need to be properly set up and configured in iTunes Connect before it can be submitted to Apple for review and ultimately released for sale or as a free app in the App Store.
iTunes Connect can be used for the following:
* Set the application's name (as displayed in the App Store ().
* Your app’s icon, sized 1024 by 1024 pixels.
* Provide screenshots or video of the application in action on the iOS devices it supports. (More details about sizes can be found here)
* Provide a clear, succinct description of the application including it's features and benefit to the end-user.



Before an .iOS application can be uploaded to iTunes Connect for distribution through the App Store, you will need to create a record for the application in iTunes Connect. This record includes all the information about the application as it will appear in the App Store (in as many languages as required) and all of the information needed to manage the app through the distribution process.
To add an iOS application to iTunes Connect, you will need to be the Team Agent or a user with an Admin or Technical role.


Do the following:
* login to the iTunes Connect Portal using your Apple developer credentials.
* Select My Apps:
* Click the "+" in the upper left-hand corner and select New iOS App:
* iTunes Connect will display the New iOS App dialog:
    * Enter a Name and Version Number for the application as they should be displayed in the App Store.
    * Enter an SKU number, this is a unique, constant, identifier that will be used to track the application. It will not be displayed to the end-user and it cannot be changed once the app has been created.
    * Select the Bundle ID for the application that you created in the developer center when you provisioned the application. This same Bundle ID will need to be used when signing the distribution bundle in Xcode.
    * Click the Create button to build the new iTunes Connect Record for the application.
The new application will be created in iTunes Connect and will be ready for you to fill in the required information such as Description, Icons & Screenshots, Pricing, Categories, Ratings, etc.

