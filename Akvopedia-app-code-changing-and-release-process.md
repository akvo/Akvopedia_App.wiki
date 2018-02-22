

# 1. CHANGING CODE

* Fixing issues or adding features
* Create issues in Github that need to resolved
* Get latest code from git in Android Studio
* Switch to develop branch
* Create a new branch from develop branch and refer to the issue number in the branch name (example: issue/10-fix-caching)
* Fix the issue in the new branch
* Merge the branch back to develop when issue has been fixed and tested
* delete the issue or feature branch
# 2. RELEASE PROCESS

## The keystore file
Obtain the rsr-release.keystore (From administrator/keeper of the file)
Place the keystore file in a folder outside the project folder (Note: This file should be placed in a secure place and should not be checked into Github)
## The gradle properties file
Navigate to the user folder (Note: on the mac it is /Users/<user name>)
Create a folder under that folder call it .gradle
Create a text file called gradle.properties and place in the .gradle folder. The path to the file would be something like /Users/<user name>/.gradle/gradle.properties
Paste the following content into it and replace placeholders with correct passwords & info

AKVOPEDIA_RELEASE_STORE_FILE=``<path to the rsr-release.keystore file>``

AKVOPEDIA_RELEASE_STORE_PASSWORD=``<store password here>``

AKVOPEDIA_RELEASE_KEY_ALIAS=``<alias here>``

AKVOPEDIA_RELEASE_KEY_PASSWORD=``<release key password here>``

## Android Studio
* Increment the versionCode in the build.gradle file
* Increment the versionName in the build.gradle file (This is displayed in the About screen)
* Change Build variant in Android Studio to prodRelease
* Click on Build menu and select Rebuild Project
* Then click on Build menu and select Build APK
* This will create a release apk file in the  release location of the project
## Github
* Ensure all code is committed and pushed to git
* Ensure the release code is merged to master branch from develop
* Sign in to Github repo
* Comment and close all the issues that were part of the release
* Close any milestone that was part of the release
* Create a release in the releases section (https://github.com/akvo/Akvopedia_App/releases)
* Enter the version number and details of what was changed with links to the issues
* Check the pre-release checkbox. (this will change when the app is promoted to production)
## Play store
* Sign in to Play store console
* Select the Akvopedia application (the Published one)
* Under Release management select App releases
* Select MANAGE BETA
* Click on Create Release
* Upload the release apk
* Complete the beta rollout process and then notify testers to test the new app
## Final rollout
* Once the beta app has been tested and if it is all ok then sign in to Play console again
* Under Release management select App releases
* Select MANAGE BETA
* Click on Promote to Production
* Complete the production rollout process
## Github
* Sign in to Github repo
* Edit the release
* Uncheck the pre-release checkbox and save