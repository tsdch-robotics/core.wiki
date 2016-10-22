Trinity Robotics uses the ZTE Speed for both robot controllers and driver stations. This documents our per-phone setup process.

# Initial setup
  - Remove the SIM card from the phone. Pry the back cover off and push on the SIM card to eject it.
  - Power up the phone by holding the power button until the phone lights up and buzzes.
  - Disable Talkback by clicking Next
  - Select English as the language
  - Connect to a WiFi network and click Next
  - When the UICC error box appears, tap OK
  - When hands-free activation appears, tap Activate
  - Once self-service appears, tap Done or Exit
  - Turn on Airplane Mode, then turn on WiFi
  - Let sit for 2 minutes
  - Perform system updates; phone should be at `N9130V1.0.0B11` (as of this writing)

# Configuration
## Enable developer tools and USB debugging
  - In Settings > About phone, tap on SW Version 7 times (until it says "You are now a developer!")
  - Tap the back button, then tap Developer options
  - Tap USB debugging to enable it
  - In Settings > Connect to PC, check Don't ask me again

## Disable apps
In Settings > Apps, swipe right twice to access the all apps panel.

Disable the following apps: Android Live Wallpapers, Basic Daydreams, Black Hole, Browser, Bubbles, Calendar Storage, Chrome, Cloud Print, Contacts Storage, Dialer, Drive, Email, Exchange Services, Gmail, Google Account Manager, Google Backup Transport, Google Calendar Sync, Google Contacts Sync, Google One Time Init, Google Partner Setup, Google Pinyin, Google Play Books, Google Play Games, Google Play Movies & TV, Google Play Music, Google Play Newsstand, Google Play Store, Google Text-to-Speech Engine, Google+, Hangouts, Home screen tips, Magic Smoke Wallpapers, Maps, Market Feedback Agent, Music, Music Visualization Wallpaper, MusicFX, OpenWnn, Phase Beam, Photo Screensavers, PhotoEditor, Print Spooler, Setup Wizard, SprintChameleonProvider, Street View, Swype, TalkBack, TouchPal Spanish Pack, TouchPal X, Video Player, Weather, YouTube. 

***REBOOT*** after this step.

## Notification shade tweaks
Pull down the notification shade, and tap the arrow in the upper-right corner. Tap the following buttons to turn these features off:
  - GPS
  - Auto Rotate
  - Sync
  - `AUTO` (next to brightness)

## Main Settings tweaks
  - **WiFi configuration** (in the WiFi menu)
    - *Forget connected WiFi*: tap and hold on the WiFi network used in initial setup, then tap Forget network
    - *Disable network notification* tap three dots > Advanced, then uncheck Network notification
    - *Rename device*: tap three dots > Wi-Fi Direct
      - In the bottom bar, tap Rename Device
      - Name driver stations `####-DSx` (e.g. `2827-DS1`)
      - Name robot controllers `####-RCx` (e.g. `3587-RC2`)
  - *Display*
    - Sleep: 10 minutes
    - Daydream: off
  - *Language and Input*
    - Default: Android Keyboard (AOSP)
    - Disable Google voice typing
  - *Security*
    - Tap Unknown sources to enable it
    - Owner info: tap Show owner info checkbox, set info to "FTC xxxz - Robot Controller/Driver Station y"
  - *Disable animations*: in Settings > Developer tools, set Window/Transition/Animator scale to Animation off

## Installing the driver station software
Connect the phone to a computer with Android Studio and the `ftc_app` package. Open a terminal. From the directory that adb is in (usually `~/Android/Sdk/platform-tools`), type the following command:
> `./adb install ~/Desktop/ftc_app/doc/apk/FtcDriverStation-release.apk`

If updating the driver station app, first run `./adb shell pm uninstall com.qualcomm.ftcdriverstation`.

## Installing the robot controller software
**Don't.** Let the teams do that from their coding laptops.

## Home screen setup
  - Delete all widgets and default icons
  - In bottom dock: Camera, FTC Driver Station, File Manager, Settings
  - Add FTC Driver Station/Robot Controller to middle desktop (3rd row 2nd column)

# Pairing
  - Ensure that WiFi is enabled on both the driver station and robot controller
  - *Robot controller*: Open the robot controller software
  - *Driver station*: Open the driver station software
  - *Driver station*: Tap the three dots in the upper right corner, tap Settings, then tap Connect with Robot Controller
  - *Driver station*: Tap the robot controller you want to pair with, then tap the Back button twice
  - *Robot controller*: When the invitation to connect to the driver station pops up, tap Accept