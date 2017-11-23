Here is the video for ADB setup steps listed below
https://www.youtube.com/watch?v=PHZLMSz-2FM&t=4s

On Windows Machine find where ADB is located:

* Press "Windows" + R in the run command type %appdata% and press Enter. 
* In the Windows Explore got up a step to AppData directory
* Navigate to Local -> Android -> sdk -> platform-tools
* Right click in the address bar and copy the path
* Right click on Windows icon and select "System Options" and then "Advanced System Settings" options
* Click on "Environment Settings"
* Select "Path" variable then click "Edit" then "New" and paste the address that you copied in the steps earlier. Press "Enter" and "OK" then close all windows you opened as part of this process.
* Restart Android Studio
* Click "Terminal" on the bottom of Android Studio.  It will open a windows command line.
* Type "adb" to make sure adb command is working
* From there follow instructions in the following link https://stackoverflow.com/questions/24663246/use-adb-over-tcpip-in-android-studio .

To log messages and view messages to be viewable in Android studio follow the following instructions:

https://developer.android.com/studio/debug/am-logcat.html


