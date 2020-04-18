### : Deployment for Android :

  ## Step: 1 Create a Developer Account

       https://play.google.com/apps/publish/signup/

  ## Step: 2 Link Your Merchant Account
      1) Sign in to your Play Console
      2) Click on Download Reports – Financial
      3) Select ‘Set up a merchant account now’
      4) Fill out your business information

   Once you create the profile, it will be automatically linked to your developer account.

  ## Step: 3 Create an App

      1) Navigate to the ‘All applications’ tab in the menu
      2) Click on 'Create Application'
      3) Select your app’s default language from the drop-down menu
      4) Type in a title for your app
      5) Click on “Create”

      The title of your app will show on Google Play after you’ve published. Don’t worry too much about it at this stage; you can always change the name later.

      After you’ve created your app, you’ll be taken to the store entry page. Here, you will need to fill out all the details for your app’s store listing.

  ## Step: 4 Prepare Store Listing

    Before you can publish your app, you need to prepare its store listing. These are all the details that will show up to customers on your app’s listing on Google Play.

    Note: You don’t necessarily have to complete this step before moving on to the next one. You can always save a draft and revisit it later when you’re ready to publish.

    The information required for your store listing is divided into several categories:

        1)  Product Details
        2)  Graphic Assets
        3)  Languages & Translations
        4)  Categorization
        5)  Contact Details
        6)  Privacy Policy


  ## Step: 5 Upload APK to an App Release 
     Your APK file contains all the elements needed for your app to actually work on a device.
     Once you’ve picked an option, click on ‘Create release.’

  ## Step: 6 Provide an Appropriate Content Rating

      To rate your app, you need to fill out a content rating questionnaire. You can access it when you select your app in the Play Console and navigate to ‘Store presence’ – ‘Content rating’ on the left menu.

      To create a release, select the app you created in Step 3. Then, from the menu on the left side, navigate to ‘Release management’ -> ‘App releases.’


  ## Step: 7 Set Up Pricing & Distribution
    Remember, you can always change your app from paid to free later, but you cannot change a free app to paid. 
    For that, you’ll need to create a new app and set its price.

    You can also choose the countries you wish to distribute your app in, and opt-in to distribute to specific Android devices and programs too.


 ## Step: 8 Rollout Release to Publish Your App
    You’re almost done. The final step involves reviewing and rolling out your release after making sure you’ve taken care of everything else.

    Before you review and rollout your release, make sure the store listing, content rating, and pricing and distribution sections of your app each have a green checkmark next to them.

    Once you’re sure you’ve filled out those details, select your app and navigate to ‘Release management’ – ‘App releases.’ Press ‘Edit release’ next to your desired release, and review it.

    Next, click on ‘Review’ to be taken to the ‘Review and rollout release’ screen. Here, you can see if there are any issues or warnings you might have missed out on.

    Finally, select ‘Confirm rollout.’ This will also publish your app to all users in your target countries on Google Play.


###  : Deployment for iOS :



  ## Code Signing: Create an iOS distribution provisioning profile and distribution certificate

    1) First, add your Developer Program account to Xcode if you haven’t already. From the top menu, select Xcode, then choose Preferences.

    2) Click on Accounts. In the bottom left corner of the window, press the + sign, then Add Apple ID….

    3) Enter the Apple ID and password you use for the Apple Developer Program, then click Sign In.

    4) Next, enable automatic signing. From the Project Editor, choose a target and select General.

    5) Scroll down to the “Signing” section and click on the triangle icon to expand the settings.

    6) Click on the box to Automatically manage to sign. Select your tea

  ## GET AN APP STORE CONNECT ACCOUNT BY:
    https://developer.apple.com/support/app-store-connect/#//apple_ref/doc/uid/TP40011225-CH25-SW1

  ## ADD A NEW APP

    In the App Store Connect dashboard, select My Apps.

    Click on the + sign in the upper left-hand corner, then New App.

    To create a new App Store Connect record, you’ll need these details: platform, app name, default language, bundle ID, and SKU. You can’t really change these details later, so be sure of what you enter.

    Use keywords in your app name to optimize for discovery.

    The bundle ID must be an exact match of the bundle identifier in your Xcode project Info.plist file (in the target’s General > Identity section).

    The SKU is not visible to users and is up to you to set. It can be an identifier you use in your company or something else that is meaningful for you. Acceptable characters include letters, numbers, hyphens, periods, and underscores, and it must begin with a letter or number.

  ## Archive and upload your app using Xcode

    In Xcode, select Generic iOS Device as the deployment target.

    Choose Product from the top menu and click on Archive.

    The Xcode Organizer will launch, displaying any archives you’ve created in the past.

    Make sure the current build is selected and click on Upload to App Store in the right-hand panel.

    Select your credentials and click Choose.

    In the next window that appears, click on Upload in the bottom right-hand corner.

    A success message will appear when the upload has completed. Click Done.