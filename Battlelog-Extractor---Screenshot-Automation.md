# Overview
This step automates your android phone's clicking and scrolling to take screenshots to be used in the reading of the battlelog.
Screenshot automation is done by running a batch script which will call adb functions.

## Notes
1. I am using Samsung Galaxy S7 Edge. If you are using another phone, the adb sendevent values may be different.

## Scripts used
1. BattleLogScreenshot.bat

## Software needed
1. Android Studio

## Basic Setup
1. Make sure developer options is turned on
2. Turn on USB debugging 
3. Before running the script, you may want to go to settings -> Notifications and turn off all notifications. This is so that the phone's notifications will not interfere with the screenshots taken.
4. Plug in your phone into your computer then go to the "Test Functionality" section

## Test Functionality
1. Go to BattleLogScreenshot.bat -> line 8 and make sure the platform-tools directory is set to where your platform-tools folder is
2. Go to line 67 and comment away adb.exe shell reboot
3. Open cmd or powershell and type BattleLogScreenshot.bat 2
4. You should see your screen jumping and taking screenshots into the /Images/1 folder. Once 125 screenshots are taken, it should automatically go to the next page and then start taking screenshots into /Images/2 folder.
5. If there are no issues with this, you are good to go. Go to the "**How to use**" section
6. If there are issues, this means that the values given to adb is different from your phone. You'll need to manually key in the values yourself. Go to the "**adb setup**" section

## How to use
1. For post V8.0.0 update, just type BattleLogScreenshot.bat 20
2. The 20 refers to how many times "next page" will be clicked.
3. After all the screenshots are taken, this will automatically run the ImageTrim.bat script, which prepares the images taken for OCR reading.
4. Don't worry if there are a lot of duplicate screenshots at the end, we'll sort them out at the parsing phase. Since we don't know exactly how many screenshot we need to take for the entire minute, we'll be greedy and take more than needed.

## Capturing halfway
If you want to capture 20 pages but for whatever reason, it stops before 20 due to reasons (cable disconnect, internet disconnect etc)..
1. Manually go to the page you want to start from
2. At line 3, change set page's value to the current page
3. Type BattleLogScreenshot.bat 20 and it will continue from that page
4. Remember to change back set page's value

Eg, if I took screenshots until page 8 and my cable got disconnected.
1. Go to page 8 of the battlelog in Sinoalice
2. In BattleLogScreenshot.bat, set page=8
3. Type BattleLogScreenshot.bat 20

## ADB Setup
This part will be very tedious because there will be a lot of experimenting.  
We'll be using adb's getevent functionality to record our scrolling and then replay that action multiple times to take our screenshots.  
If you already know how to do this, then ignore this section and replace the sendevent values in BattleLogScreenshot.bat with yours.  

This is the link that I used to get this to work  
https://stackoverflow.com/questions/25363526/fire-a-pinch-in-out-command-to-android-phone-using-adb/25629952#25629952  

Here is a step by step breakdown with screenshots
1. Go to your Android\Sdk\platform-tools folder
2. Open a cmd/powershell window here and run adb.exe shell getevent > a.txt
3. Go to your phone and scroll slowly until the last line is near the top. (Refer to screenshot)  
    a. Don't worry about knowing where to stop at this point of time. Getting the scrolling to work is the main thing to do here
    b. As for where to stop, we'll discuss it more at the Screenshot processing portion.

***


***

4. Once that is done, press Ctl + C to stop adb.





