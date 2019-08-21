Localization is stored first in the server then the sdk retrieves the data and stores the data locally
and only does checkVersion every run when version does not match on the server version it does fetching based on the appID
then saves the localization locally on the device 

process of retrieving localization is using this instantiating the 

# Code for using the SDK
let clfunc=MainCLLLocalizationLJ(handler: self);

clfunc.checkVersion(id: "1ee");

inside the finishSettingUp method under the sdk protocol which needs to be implemented on the calling viewcontroller

this is how to retrieve the localization using the sdk

on my dummy server 1 - English, 2 - Japanese, 3 - Chinese 

* myLocalLabel.text=clfunc.getLocalization(local: "Please Stay With Me", langID: 3);

Problem i am trying to solve based on this sdk is to ease my development task which is everytime there are 
changes in the localization you have to upload new builds and such in my case is a pain in the ass so i build this tool to help me and other developers out there having the same problems in order to update the localization all you need to do is update the app version on your web server table then wolla! the sdk will handle the rest and will update the localization on your app without you having to upload new builds for apple store 



# Tables:

## Localization
* key
* value
* langID
* appID

## Versioning
* table (Localization)
* version
* appID

Feel free to modify the Base Code upon your needs right now this is my setup 

# Server Code:
https://github.com/ljbdelacruz/NodeJS_BareBone/tree/ClientLocalization

# FYI
i am using realm as storage for localization and userdefaults for storing the localizationVersion


### To Explore how to use the SDK feel free to access this repository:
https://github.com/ljbdelacruz/testProject





 

