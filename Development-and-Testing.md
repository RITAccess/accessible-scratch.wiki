##Installing
1. install [32 bit java](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (ensure that it is listed on your path)
2. install [node](http://nodejs.org/)
3. in the root directory, run `npm install`
4. `npm run build`
5. Launch in your browser of choice `bin\scratch.swf`

_if it fails, try cloning the repo again and doing a fresh `npm install`_

##Debugging (in IntelliJ and Chrome)
### Installing Flash Debug for Chrome
1. Navigate to `chrome://plugins/`
2. Disable *Adobe Flash Player*
3. Install the debug version for Chromium and Opera here: http://www.adobe.com/support/flashplayer/downloads.html
4. Navigate to `chrome://plugins/`
5. Expand the details tab (located at the top right of the table)
6. Make sure that the Chrome Flash player (under `Google\Chrome\Applications\...`) is disabled, and the one under `system32\Macromed\Flash\...` is enabled.

[![image](https://cloud.githubusercontent.com/assets/326557/6511424/cf78a718-c33a-11e4-9f70-f4a0830e0a12.png)](https://cloud.githubusercontent.com/assets/326557/6511424/cf78a718-c33a-11e4-9f70-f4a0830e0a12.png)

### Setting the Debugger in IntelliJ

*You can follow these instructions [here](https://www.jetbrains.com/idea/help/build-configuration.html) specifically, under *Managing build configurations and their settings**

0. Open the project as a folder in IntelliJ
1. Open the Project Structure dialog (`ctrl+shift+alt+s`)
2. Under _Project Settings_, select _Modules_
3. Remove the already existing accessible-scratch folder (*this won't delete your folders*)
4. Select Add > New Module
5. Use the following settings
[![image](https://cloud.githubusercontent.com/assets/326557/6089986/724e7bfe-ae3a-11e4-942d-2cdaa16c5908.png)](https://cloud.githubusercontent.com/assets/326557/6089986/724e7bfe-ae3a-11e4-942d-2cdaa16c5908.png)
6. If you need to add the flex sdk, first click the `...` near Flex/AIR sdk
7. Add a new Flex/AIR sdk, and select the following directory in the file browser: `\accessible-scratch\node_modules\flex-sdk\lib\flex_sdk`
8. Click OK to continue with the settings page in step 5.
9. Name the module accessible-scratch (and delete the preceding version of the name in the directories)
[![image](https://cloud.githubusercontent.com/assets/326557/6511811/2a1b17f8-c33d-11e4-8148-ac4762c23538.png)](https://cloud.githubusercontent.com/assets/326557/6511811/2a1b17f8-c33d-11e4-8148-ac4762c23538.png)
10. You'll need to edit some settings for the modules, under *Project Structure*, set the Main class to *Scratch* and the Output folder to `...\accessible-scratch\bin`
[![image](https://cloud.githubusercontent.com/assets/326557/6513658/7690ec54-c34a-11e4-8b60-aa7691d1eec2.png)](https://cloud.githubusercontent.com/assets/326557/6513658/7690ec54-c34a-11e4-8b60-aa7691d1eec2.png)
11. Make sure you have all of the following dependencies listed below in the dependencies tab.
[![image](https://cloud.githubusercontent.com/assets/326557/6517482/71b51bf0-c369-11e4-986b-665a96af4f78.png)](https://cloud.githubusercontent.com/assets/326557/6517482/71b51bf0-c369-11e4-986b-665a96af4f78.png)
12. Under the compiler options for the module, add the conditional compiler options for SCRATCH::allow3d, which you can set to `true`
13. Paste the following text under _Additional compiler options_
```
 --static-link-runtime-shared-libraries=true --accessible
```

14. The final page should look something like this...
[![image](https://cloud.githubusercontent.com/assets/326557/6517402/9692b884-c368-11e4-8f76-bc767a69ba55.png)](https://cloud.githubusercontent.com/assets/326557/6517402/9692b884-c368-11e4-8f76-bc767a69ba55.png)
15. You can _Make Project_ to validate that you set up everything correctly.
16. After that you should be able to click on the bug icon to start debugging in chrome