# Installation (Windows)
Note: this was tested on a Windows 8.1 Pro 64-bit machine with a japanese locale. If you are using a 32-bit machine make appropriate changes. "¥" symbol is a "\\".
### Common  
##### I. Git  
1. Go to [https://git-scm.com/download/win](https://git-scm.com/download/win) and select "64-bit Git for Windows Setup".  
![](assets/g1.jpg)  
  
2. Launch the executable and click "Next".  
![](assets/g2.jpg)  
  
3. Set the installation path and click "Next".  
![](assets/g3.jpg)  
  
4. For a minimal setup you can uncheck everything. I left options useful for developers. Click "Next".  
![](assets/g4.jpg)  
  
5. Click "Next".  
![](assets/g5.jpg)  
  
6. Irrelevant, as you won't be editing anything directly through git. You can set some editor or just click "Next".  
![](assets/g6.jpg)  
  
7. Click "Next".  
![](assets/g7.jpg)  
  
8. Click "Next".  
![](assets/g8.jpg)  
  
9. Click "Next".  
![](assets/g9.jpg)  
  
10. Select the "Checkout Windows-style" option and click "Next".  
![](assets/g10.jpg)  
  
11. Click "Next".  
![](assets/g11.jpg)  
  
12. Click "Next".  
![](assets/g12.jpg)  
  
13. Click "Next".  
![](assets/g13.jpg)  
  
14. Click "Next".  
![](assets/g14.jpg)  
  
15. Click "Install".  
![](assets/g15.jpg)  
  
16. Uncheck "Launch Git Bash" and click "Next".  
![](assets/g16.jpg)  
  
##### II. Java Development Kit 1.8  
1. Go to [https://adoptopenjdk.net/releases.html](https://adoptopenjdk.net/releases.html) and select OpenJDK 8 (LTS) / HotSpot / Windows / x64. Download JDK with .msi extension.  
![](assets/j1.jpg)  
  
2. Launch the executable and click "Next".  
![](assets/j2.jpg)  
  
3. Accept terms and click "Next".  
![](assets/j3.jpg)  
  
4. Include the "Set JAVA_HOME variable" option and click "Next".  
![](assets/j4.jpg)  
  
5. Click "Install".  
![](assets/j5.jpg)  
  
6. Verify that a system environment variable "JAVA_HOME" has been created.  
![](assets/j6.jpg)  
  
##### III. IntelliJ IDEA Community Edition  
1. Go to [https://jetbrains.com/idea/download/](https://www.jetbrains.com/idea/download/) and click "Download" under the "Community" label to download.  
![](assets/ij1.jpg)  
  
2. Launch the executable and click "Next".  
![](assets/ij2.jpg)  
  
3. Set the installation path and click "Next".  
![](assets/ij3.jpg)  
  
4. Create a desktop shortcut and file associations and click "Next".  
![](assets/ij4.jpg)  
  
5. Click "Next".  
![](assets/ij5.jpg)  
  
6. Check "Run IntelliJ IDEA Community Edition" and click "Finish".  
![](assets/ij6.jpg)  
  
7. Accept terms and click "Continue".  
![](assets/ij7.jpg)  
  
8. Click "Don't send".  
![](assets/ij8.jpg)  
  
9. Click "Next Default Plugins".  
![](assets/ij9.jpg)  
  
10. If Swing, Android or Plugin Development plugin are enabled, disable them as they are not needed, then click "Next Featured Plugins".  
![](assets/ij10.jpg)  
  
11. Click "Start using IntelliJ IDEA".  
![](assets/ij11.jpg)  
  
12. Now IntelliJ is ready to open a project.  
![](assets/ij12.jpg)  
  
13. On repository page, click "Clone".  
![](assets/ij13.jpg)  
  
14. Copy the address.  
![](assets/ij14.jpg)  
  
15. Back in IntelliJ, select "Get from Version Control", paste the command in the new window, select desired project path and click "Clone".  
![](assets/ij15.jpg)  
  
16. If it asks you for credentials, enter them and click "Log In".  
![](assets/ij16.jpg)  
  
17. Wait for the project to import. After it finishes it should look like this.  
![](assets/ij17.jpg)  
  
18. On the top menu Go to File -> Settings, and then in the new window to Build, Execution, Deployment -> Build Tools -> Gradle and set to build and run tests using IntelliJ IDEA.   
![](assets/ij18.jpg)  
  
### Android  
##### I. Prepare device  
1. Set preferred language. This matters because for example date picker in "English (United States)" uses MM-DD-YYYY, so you need to decide on one Language and stick to it.  
![](assets/p1.jpg)  
  
2. Find build number field.  
![](assets/p2.jpg)  
  
3. Click build number seven times to unlock developer options.  
![](assets/p3.jpg)  
  
4. Go into the developer options and turn on USB debugging.  
![](assets/p4.jpg)  
  
5. Click "OK".  
![](assets/p5.jpg)  
  
6. This will show up when setting up Android SDK. When it does, check "Always allow from this computer" and click "Allow".  
![](assets/p6.jpg)  
  
7. Download and install the Appium Test Helper from [Play Store](https://play.google.com/store/apps/details?id=com.sengami.appium_test_helper_android) or [Github](https://github.com/KamilSucharski/appium_test_helper_android). Launch it and enable test mode.  
![](assets/p7.jpg)  
  
8. Download and install the Sample Testable App from [Play Store](https://play.google.com/store/apps/details?id=com.sengami.sample_testable_app_android) or [Github](https://github.com/KamilSucharski/sample_testable_app_android).  
  
##### II. Android SDK  
1. Go to [https://developer.android.com/studio#downloads](https://developer.android.com/studio#downloads) and select "android-studio-ide-*-windows.exe" to download Android Studio.
![](assets/as1.jpg)  
  
2. Accept terms and download.  
![](assets/as2.jpg)  
  
3. Launch the executable and click "Next".  
![](assets/as3.jpg)  
  
4. Uncheck "Android Virtual Device" and click "Next".  
![](assets/as4.jpg)  
  
5. Set the installation path and click "Next".  
![](assets/as5.jpg)  
  
6. Click "Install".  
![](assets/as6.jpg)  
  
7. Check "Start Android Studio" and click "Finish".  
![](assets/as7.jpg)  
  
8. If it prompts you to import previous settings, click "OK".  
![](assets/as8.jpg)  
  
9. Click "Don't send".  
![](assets/as9.jpg)  
  
10. Click "Next".  
![](assets/as10.jpg)  
  
11. Set the installation path (and remember it!), then click "Next".  
![](assets/as11.jpg)  
  
12. Click "Finish".  
![](assets/as12.jpg)  
  
13. Wait for downloads to complete and click "Finish".  
![](assets/as13.jpg)  
  
14. Close Android Studio. You can uninstall it if you want. Just make sure not to remove the Android SDK.  
![](assets/as14.jpg)  
  
15. Set a new system environment variable with name "ANDROID_HOME" and value same as your Android SDK installation path.  
![](assets/as15.jpg)  
  
16. Update the PATH system environment variable. If your Android SDK path is XYZ, then at the end add ```;XYZ\platform-tools\```. If your PATH window allows you to add separate entires in new lines (Windows 10) add an entry with value ```XYZ\platform-tools\```.   
![](assets/as16.jpg)  
  
17. Re-login to your account, or reboot your PC. Launch the command line and type ```adb devices```. A prompt should show on your connected device. After accepting type ```adb devices``` again, and it should display it as authorized.  
![](assets/as17.jpg)  
  
### iOS  
iOS testing is not supported on Windows machines  
### Appium  
1. Go to [https://github.com/appium/appium-desktop/releases/](https://github.com/appium/appium-desktop/releases/) and download the newest stable Appium with the .exe extension.  
![](assets/a1.jpg)  
  
2. Launch the executable and choose "Anyone who uses this computer (all users)" and click "Install".  
![](assets/a2.jpg)  
  
3. Check "Run Appium" and click "Finish".  
![](assets/a3.jpg)  
  
4. Click "Edit Configurations" and and verify that the Environment Variables are the same as in the system.  
![](assets/a4.jpg)  
  
5. Click "Start Server".  
![](assets/a5.jpg)  
  
6. Appium is now running.  
![](assets/a6.jpg)  
  
7. Back in Intellij open the class SampleListAndroidTest by clicking Shift twice and typing the name. Click the green arrow next to a test to run it and verify that Appium is properly configured.  
![](assets/a7.jpg)  