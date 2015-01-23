# Basic guide to build Overlays

**First and foremost this guide is based on one Brian Gill wrote, they are his pictures as well**

**Prerequisites:**

[Android Studio](http://developer.android.com/sdk/index.html)

Text Editing program (I recommend [Notepad++](http://notepad-plus-plus.org/))

[Apktool](https://code.google.com/p/android-apktool/)

**Step 1:**

Install all of the Prerequisites

**Step 2:**

Update the following options in sdk manager to the mentioned versions

    Android SDK Tools  Rev. 24.0.2
    Android SDK Platform-tools Rev. 21
    Android SDK Build-tools Rev. 21.1.2

**Step 3:**

Go [here](https://github.com/BitSyko/Hangouts_overlay) and download the the example repo as a zip

**Step 4:**

Extract the folder to wherever you like but keep in mind your entire project is in that folder

**Step 5:**

Launch Android Studio and go to the Import an existing android project
![](http://i.imgur.com/uXHfjoq.png)

**Step 6:**

Find the folder where you extracted the zip too and click import
![]( http://i.imgur.com/6yAM35l.png)

**Step 7:**

It will then start loading up and processing everything (If you get a gradle warning select do not show again and exit the warning)
![](http://i.imgur.com/Yrle6wP.png)

**Step 8:**

Now go to the build menu and select rebuild (This makes sure everything is setup properly and will make your life easier when you are debugging)
![](http://i.imgur.com/BGBkt2D.png)

**Step 9:**

Now to get the apk you just made go to your projects folder and then out/production/hangouts-overlay and move it to your device

**Great job! You have your first overlay built**